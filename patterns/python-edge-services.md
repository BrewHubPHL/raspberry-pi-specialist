# Python Edge HTTP Services

**Impact:** CRITICAL  
**Tags:** flask, fastapi, hid, cors

## Pattern: small sync/async HTTP daemon

```python
# scale_server.py (illustrative shape)
from flask import Flask, request, jsonify

app = Flask(__name__)
SHARED_SECRET = os.environ.get("PI_SHARED_SECRET")
ALLOWED_ORIGINS = os.environ.get("ALLOWED_ORIGINS", "").split(",")

@app.before_request
def auth():
    if SHARED_SECRET and request.headers.get("X-Pi-Auth") != SHARED_SECRET:
        return jsonify({"error": "unauthorized"}), 401

@app.get("/health")
def health():
    return {"ok": True, "scale": scale_status(), "printer_ok": cups_ok()}

@app.get("/weight")
def weight():
    return read_scale()  # { weight_oz, stable, status, ts }

@app.post("/print")
def print_label():
    url = request.json.get("label_url")
    validate_shippo_host(url)  # allowlist hosts only
    return queue_cups_print(url)
```

## Env contract

| Var | Purpose |
|-----|---------|
| `PI_PORT` | Listen port (default 5001) |
| `PI_SHARED_SECRET` | Required in prod — matches `NEXT_PUBLIC_PI_TOKEN` in Doppler |
| `ALLOWED_ORIGINS` | CORS allowlist for browser POS |
| `SHIPPO_ALLOWED_HOSTS` | Label download host suffix allowlist |

## HID polling

Poll interval ~200ms; expose `stable` flag so UI doesn't auto-capture jitter.

## Security

- Never fetch arbitrary URLs on `/print` — host allowlist only
- Log warning if secret unset (auth disabled)
- Bind `0.0.0.0` only on trusted LAN — not public WAN without tunnel

## References

- Flask / FastAPI deployment behind systemd
