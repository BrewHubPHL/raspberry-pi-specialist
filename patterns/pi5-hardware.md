# Pi 5 Hardware & Constraints

**Impact:** CRITICAL  
**Tags:** pi5, arm64, ram, usb

## Minimum viable

| Model | RAM | Use |
|-------|-----|-----|
| Pi 5 | 8GB | Edge API + optional light Docker |
| Pi 4 | 4GB+ | Scale/print daemon only |
| Pi 3 / 2GB | — | Avoid Coolify; too tight |

## Workload fit

| Good on Pi | Poor on Pi |
|------------|------------|
| USB HID scale polling | Heavy Next.js SSR build farm |
| CUPS label print queue | Large Postgres instance |
| Single Python FastAPI/Flask daemon | ADK brain + MCP (→ Hetzner) |
| Tailscale + cloudflared | High-concurrency Workers substitute |

## USB peripherals

- DYMO / HID scales need **udev rules** for `plugdev` permissions
- Thermal printers via **CUPS** queue names (stable string in env)
- Powered USB hub for scale + printer draw

## Thermals & power

Official Pi 5 PSU recommended. Throttle under sustained load — monitor `vcgencmd get_throttled`.

## Storage

Prefer SSD over SD-only for Docker/Coolify. SD wear kills prod silently.

## References

- [Raspberry Pi 5 docs](https://www.raspberrypi.com/documentation/computers/raspberry-pi-5.html)
