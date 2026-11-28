# Next.js LAN Integration

**Impact:** HIGH  
**Tags:** nextjs, hooks, cors, client, https, mkcert

## Env

```
NEXT_PUBLIC_PI_SCALE_URL=https://edge-pi.local      # TLS proxy in front of the daemon on :5001
NEXT_PUBLIC_PI_TOKEN=<same as PI_SHARED_SECRET>
```

`NEXT_PUBLIC_*` values are **build-time**: changing either one needs a rebuild and redeploy
of whatever serves the POS. If the app sets a CSP, add the Pi's origin to `connect-src`
(derive it from the same env var so the two can't drift).

**The token is a speed-bump, not a credential.** It ships in the client bundle, so anyone
with DevTools on the kiosk can read it. It stops casual LAN scanners, guest-Wi-Fi pivots and
unauthenticated devices — nothing more. The real write protection is the Pi's fail-closed
`/print` (secret **and** strict origin allowlist; see `python-edge-services.md`). The
longer-term fix is a server-side proxy that signs Pi calls (HMAC) so no secret ships to the
browser.

## HTTPS to the Pi: Caddy + mkcert

A POS served over HTTPS **cannot fetch `http://` URLs** — browsers block mixed content.
So the Pi needs TLS on the LAN, with a cert every POS device trusts:

1. On the Pi: `mkcert -install`, then `mkcert <pi-name>.local localhost <pi-lan-ip> 127.0.0.1 ::1`.
2. Copy the cert + key where Caddy can read them (`root:caddy`, dir 750, files 640).
3. Caddyfile:

   ```
   <pi-name>.local, <pi-lan-ip> {
       tls /etc/caddy/certs/<cert>.pem /etc/caddy/certs/<cert>-key.pem
       reverse_proxy localhost:5001
       # No CORS headers here. The daemon emits them against its own origin
       # allowlist; a Caddy `Access-Control-Allow-Origin "*"` would override that
       # and bypass the allowlist. Don't strip X-Pi-Auth either.
   }
   ```

4. Install the mkcert **root CA** (`$(mkcert -CAROOT)/rootCA.pem`) on every device that loads
   the POS:
   - **iPad / iPhone (incl. the Capacitor shell's WKWebView):** AirDrop the `.pem` →
     Settings → Profile Downloaded → Install, **then** Settings → General → About →
     **Certificate Trust Settings → enable** the CA. The second step is easy to miss and the
     fetch fails without it.
   - **macOS:** `sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain <file>`.
   - **Android:** Settings → Security → Encryption & credentials → Install a certificate → CA certificate.
5. **Never copy `rootCA-key.pem` off the Pi.** Anyone holding it can mint certs every
   trusting device will accept.

Renewal: mkcert leaf certs last roughly two years (check with
`openssl x509 -noout -enddate`); re-issue on the Pi and reload Caddy — no POS rebuild, the CA
is unchanged. A new CA (about once a decade) means re-trusting it on every device.

## Client hook pattern

```typescript
// Poll /weight every ~800ms while the ship modal is open
const res = await fetch(`${PI_SCALE_URL}/weight`, {
  headers: { 'X-Pi-Auth': PI_TOKEN },
});
const data = await res.json(); // { weight_oz, weight_lbs, weight_g, stable, status, ts }
// Use data.stable (and !isStale) before auto-filling shipping weight
```

`status` values the UI must handle: `disconnected`, `zero`, `reading`, `stable`, `fault`,
`under_zero`, `over` from the Pi, plus a client-side `connecting` before the first answer.

**Staleness:** compute `isStale` when the Pi answers but `ts` (last HID decode) is older than
a few seconds (~5 s). That is the "Pi reachable, scale not moving" case a connected boolean
misses — show it, and don't auto-capture a stale weight.

## Rules

| Rule | Why |
|------|-----|
| Never use Pi weight as final charge weight without server verify | Edge input untrusted |
| Stop polling when modal closes | Reduce Pi load |
| Handle every status above, plus `isStale` | HID unplug and wedged decodes both happen |
| Capacitor iPad uses same hook | Shop Wi-Fi LAN; needs the mkcert CA trusted |
| `https://` Pi URL in production | Mixed-content blocking |

## Server path

Optional Next.js Route Handler can proxy Pi for non-browser clients — still attach auth header
server-side. A signing proxy is also the way to stop shipping the token to the browser.

The server owns checkout math (rates, label purchase, order state) — see `nextjs-specialist`
zero-trust rules.

## References

- `nextjs-specialist` — client env vars, CSP
- `capacitor-mobile-specialist` — kiosk on shop iPad
- [mkcert](https://github.com/FiloSottile/mkcert) · [Caddy `reverse_proxy`](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)
