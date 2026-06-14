# BrewHub Integration (Abstract)

## Parcel Pi role

```
iPad POS (Capacitor) ──LAN──▶ Pi HTTP API
                              ├─ GET /weight  (DYMO scale)
                              ├─ POST /print   (Zebra via CUPS)
                              └─ GET /health   (monitoring)

Next.js hook polls weight while ship modal open
API Worker owns Shippo purchase + Postgres order state
```

## Secret symmetry

| Pi env | Next.js (Doppler) |
|--------|-------------------|
| `PI_SHARED_SECRET` | `NEXT_PUBLIC_PI_TOKEN` |
| `ALLOWED_ORIGINS` | shop + apex origins |

## Fleet position

`brewhub-pi` is a **fleet node** alongside Hetzner brain and shop ThinkPad — Tailscale mesh, optional tunnel, healthz in monitor worker.

## Not on Pi

- Customer chat / ADK brain
- Postgres SSOT
- Square webhook finality

## Kill switches

- No billing from raw scale ounces without server rate shopping
- No Shippo label URL hosts outside allowlist
