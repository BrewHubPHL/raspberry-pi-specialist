# Ubuntu Setup (Pi 5)

**Impact:** HIGH  
**Tags:** ubuntu, bootstrap, avahi

## OS

Ubuntu 24.04 LTS **64-bit** for Pi — or 64-bit Raspberry Pi OS per Coolify docs.

## Bootstrap checklist

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y python3-venv avahi-daemon cups
# Tailscale: curl -fsSL https://tailscale.com/install.sh | sh
# tailscale up --ssh
```

## mDNS

`avahi-daemon` → `hostname.local` (e.g. `shop-pi.local`). DHCP-reserve MAC at router for stable LAN IP fallback.

## Python venv

```bash
python3 -m venv /opt/app/venv
/opt/app/venv/bin/pip install -r requirements.txt
```

## Firewall

`ufw` on host **does not block Docker-published ports** — same invariant as Hetzner fleet. Control exposure via binding + tunnel, not ufw alone.

## References

- [Coolify Raspberry Pi OS guide](https://coolify.io/docs/knowledge-base/how-to/raspberry-pi-os)
