# Python Edge HTTP Services

**Impact:** CRITICAL  
**Tags:** http.server, stdlib, hid, cors, ssrf, cups

## Pattern: small threaded stdlib HTTP daemon

A Pi edge daemon serves a handful of endpoints to a LAN browser. The Python stdlib is
enough: `http.server.ThreadingHTTPServer` + `BaseHTTPRequestHandler`. That means no
framework wheels to build on ARM, no framework pins to chase, and a small resident set
under a systemd `MemoryMax`. Flask or FastAPI also work; pick them only when you need what
they add.

```python
# scale_server.py (illustrative shape — stdlib only; hidapi is the one dependency)
import hmac
import os
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

SHARED_SECRET = os.environ.get("PI_SHARED_SECRET", "").strip()
_raw = os.environ.get("ALLOWED_ORIGINS", "").strip()
ALLOWED_ORIGINS = frozenset(o.strip() for o in _raw.split(",") if o.strip()) if _raw != "*" else frozenset()
ANY_ORIGIN = not ALLOWED_ORIGINS          # unset or "*" = permissive (warn every boot)

class Handler(BaseHTTPRequestHandler):
    timeout = float(os.environ.get("PI_REQUEST_TIMEOUT_SEC", "15"))  # reap idle clients

    def _origin_ok(self) -> bool:
        if ANY_ORIGIN:
            return True
        origin = self.headers.get("Origin", "")
        return bool(origin) and origin in ALLOWED_ORIGINS   # strict mode: missing Origin = reject

    def _auth_ok(self) -> bool:
        if not SHARED_SECRET:
            log.warning("[AUTH DISABLED] %s %s", self.command, self.path)  # loud, per request
            return True                                                    # reads only — see below
        supplied = self.headers.get("X-Pi-Auth", "")
        return bool(supplied) and hmac.compare_digest(supplied, SHARED_SECRET)

    def do_GET(self):            # /weight, /health — reads stay up so the scale never goes dark
        if not self._origin_ok(): return self._json(403, {"ok": False, "message": "Origin not allowed"})
        if not self._auth_ok():   return self._json(401, {"ok": False, "message": "unauthorized"})
        ...  # /weight → {weight_oz, weight_lbs, weight_g, stable, status, ts}

    def do_POST(self):           # /print — the dangerous verb FAILS CLOSED
        if not self._origin_ok() or not self._auth_ok():
            return self._json(403, {"ok": False, "message": "forbidden"})
        if not SHARED_SECRET or ANY_ORIGIN:
            return self._json(503, {"ok": False, "message": "/print disabled: set PI_SHARED_SECRET and ALLOWED_ORIGINS"})
        ...  # validate label_url (full list below), download, sniff, lp

ThreadingHTTPServer(("0.0.0.0", int(os.environ.get("PI_PORT", "5001"))), Handler).serve_forever()
```

## Fail-open reads, fail-closed writes

- **Reads** (`/weight`, `/health`) may stay reachable with no secret or a wildcard origin
  list, with a loud warning on every request and every boot, so a config slip never takes
  the scale off the counter.
- **State-changing verbs** (`/print`, anything that fetches, prints or actuates) return
  **503 until BOTH the shared secret AND a non-wildcard origin allowlist are set.** A
  shared secret that ships in a browser bundle is public; without a strict origin
  allowlist a drive-by website or any LAN host could drive the printer.
- Compare secrets with **`hmac.compare_digest`**, never `==`.
- With an allowlist configured, a request **without an `Origin` header is rejected**
  (browsers always send it cross-origin; curl callers pass `-H "Origin: …"`).
- Preflight (`OPTIONS`) isn't auth-checked, but an origin outside the allowlist gets a 403,
  never an echoed wildcard.

## Env contract

| Var | Purpose |
|-----|---------|
| `PI_PORT` | Listen port (default 5001) |
| `PI_SHARED_SECRET` | `X-Pi-Auth` secret. Unset = reads warn-through, `/print` 503. Matches `NEXT_PUBLIC_PI_TOKEN` in the vault |
| `ALLOWED_ORIGINS` | CORS/Origin allowlist (comma-separated). Unset or `*` = permissive reads, `/print` 503 |
| `SHIPPO_ALLOWED_HOSTS` | Label download host allowlist, exact or suffix match |
| `ZEBRA_PRINTER_NAME` | CUPS queue name (see "ZPL vs PDF") |
| `SCALE_POLL_INTERVAL` | Seconds between HID reads (default 0.2) |
| `PI_REQUEST_TIMEOUT_SEC` | Idle-connection timeout per handler thread (default 15) — one silent LAN client must not hold the server |

## HID polling

Poll interval ~200 ms in a background thread; expose `stable` so the UI doesn't auto-capture
jitter. Stamp every reading with `ts` (time of the last successful HID decode). If that decode
is older than a few seconds, **demote it before serving** (`stable → false`) so a wedged HID
device can't keep advertising a stale-but-stable weight. The client keeps its own matching
stale threshold (see `nextjs-lan-integration.md`).

## `/print` SSRF hardening — the full check list

The label URL is untrusted even from an authenticated caller. Every check, in order:

1. **HTTPS only** — reject any other scheme.
2. **Host allowlist** — exact or `.suffix` match (`assets.example.com` matches
   `example.com`; `example.com.attacker.io` does not). Keep the list narrow: label hosts,
   not the provider's API host.
3. **Host must resolve to a public IP** — reject any address that is private (RFC1918),
   loopback, link-local (incl. the `169.254.169.254` metadata address), reserved,
   multicast or unspecified.
4. **Redirects are not followed** — a 3xx could leave the allowlist for an internal target.
   Install a no-redirect opener; treat the 3xx as a failure.
5. **Size cap** — check `Content-Length` and read at most cap + 1 bytes (5 MB is plenty for
   a 4×6 label). An oversized response must not OOM the box under `MemoryMax`.
6. **Payload magic** — accept only `%PDF-` or a plain-ASCII ZPL program (`^XA` … `^XZ`).
   Anything else (PostScript, arbitrary documents) never reaches CUPS.
7. **Generic client errors** ("Label download failed") — the detail goes to the journal
   only, so `/print` is not an SSRF oracle.
8. **Bound the request body** (a few KB of JSON) and time out both the download and `lp`.

## ZPL vs PDF

- **ZPL** → `lp -o raw` to a **RAW** CUPS queue (`lpadmin … -m raw`). No driver, no
  rasterizing; the label file is the print job. CUPS 2.4 warns that raw queues are
  deprecated — a warning only.
- **PDF** → `lp -o fit-to-page` through a **driver** queue.
- **The queue type and the label format bought upstream must agree.** A RAW queue can't print
  PDF; a driver queue can't print ZPL. Cut over both halves in the same move.
- Never point the server at the **driverless queue CUPS auto-creates** on USB re-enumeration
  (for a Zebra GX420d it shows up as `ZTC-…`). It is neither the RAW nor the driver path.
- `printer_ok` from `lpstat` only proves the queue exists, not that a printer is behind it.

## Network

- Bind `0.0.0.0` only on a trusted LAN — never public WAN without a tunnel.
- Browsers on an HTTPS page can't fetch `http://` (mixed content): front the daemon with a TLS
  reverse proxy and let **the daemon** emit CORS headers. See `nextjs-lan-integration.md`.

## References

- [Python `http.server`](https://docs.python.org/3/library/http.server.html)
- [`hmac.compare_digest`](https://docs.python.org/3/library/hmac.html#hmac.compare_digest)
- [systemd-peripherals.md](systemd-peripherals.md) — running it under systemd
