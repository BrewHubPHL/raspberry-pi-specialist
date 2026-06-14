# Fleet Networking

**Impact:** HIGH  
**Tags:** tailscale, tunnel, mdns, lan

## Layers

```
Shop iPad (Capacitor) ──WiFi LAN──▶ Pi :5001 (mDNS or static IP)
Ops laptop ──Tailscale──▶ Pi SSH / Coolify :8000
Internet ──Cloudflare Tunnel──▶ (only if deliberately exposed)
```

## Tailscale

- `tailscale up --ssh` for admin door
- Appliances: disable key expiry
- Don't confuse tailnet SSH success with password sshd health

## mDNS vs static IP

- `hostname.local` for dev ergonomics
- DHCP reservation for production stability

## Public exposure

Default **deny**. If exposing Coolify dashboard:

- Tunnel outbound-only
- Access email policy
- Never raw port-forward on shop router

## IPv6 cellular test

Verify Docker-published ports aren't reachable on public IPv6 from cellular — same fleet invariant as Hetzner boxes.

## References

- `cloudflare-specialist` → `zero-trust-tunnels.md`
- `coolify-hetzner-specialist` → `fleet-onboarding.md`
