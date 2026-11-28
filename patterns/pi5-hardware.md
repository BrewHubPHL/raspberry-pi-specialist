# Pi 5 Hardware & Constraints

**Impact:** HIGH  
**Tags:** pi5, arm64, ram, usb, rs485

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
| Single small Python HTTP daemon (stdlib or a light framework) | ADK brain + MCP (→ Hetzner) |
| RS-485 lock-board controller (one Pi per bus) | One Pi doing counter peripherals *and* a remote cabinet |
| Tailscale + cloudflared | High-concurrency Workers substitute |

## USB peripherals

- DYMO / HID scales need **udev rules** for `plugdev` permissions
- Thermal printers via **CUPS** queue names (stable string in env)
- Powered USB hub for scale + printer draw
- RS-485 lock boards via a USB-RS485 adaptor: `dialout` group, a stable `/dev/…` symlink, and
  ModemManager disabled — see [rs485-locker-controller.md](rs485-locker-controller.md)

## One job per box when cable length decides

USB tops out around 5 m. A counter Pi (scale + label printer) and a lock-bank controller (which
must sit in the cabinet's electronics bay) are **two Pis**, not one box with a long cable. Plan
one controller Pi per RS-485 bus.

## Thermals & power

Official 27 W Pi 5 USB-C PSU — non-negotiable when a data path runs over USB: the Pi 5 current-limits
its USB ports under a weak supply. Throttle under sustained load — monitor `vcgencmd get_throttled`
(Raspberry Pi OS); on Ubuntu `vcgencmd` isn't installed, use `dmesg | grep -i -E 'voltage|throttl'`.

## Storage

Prefer NVMe/SSD over SD-only for Docker/Coolify and for anything that fsyncs often (event spools).
If SD is unavoidable, a high-endurance A2 card is the floor. SD wear and unclean power loss kill
prod silently.

## References

- [Raspberry Pi 5 docs](https://www.raspberrypi.com/documentation/computers/raspberry-pi-5.html)
