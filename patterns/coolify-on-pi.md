# Coolify on Pi (Optional)

**Impact:** MEDIUM  
**Tags:** coolify, docker, arm64

Coolify runs on Pi 4/5 with **64-bit OS** and **4GB+ RAM** — suitable for a few small apps, not a full production brain.

## Install

Follow [Coolify Raspberry Pi OS Setup Guide](https://coolify.io/docs/knowledge-base/how-to/raspberry-pi-os) — verify ARM64.

## Constraints

- Build times are slow — prefer pre-built images or remote build server
- Limit concurrent containers — watch RAM (`free -h`, Coolify Sentinel)
- Prefer **Hetzner Coolify** for Python ADK / MCP; Pi for **edge** services

## cloudflared on Pi

ARM64 package:

```bash
# Example — verify latest release URL
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64.deb -o cloudflared.deb
sudo dpkg -i cloudflared.deb
```

Pair with `cloudflare-specialist` tunnel invariants.

## References

- [Coolify installation](https://coolify.io/docs/get-started/installation)
