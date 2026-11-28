# Fleet Networking

**Impact:** HIGH  
**Tags:** tailscale, tunnel, mdns, lan, tls

## Layers

```
Shop iPad (Capacitor) ──WiFi LAN, HTTPS──▶ Caddy :443 (mkcert cert) ──▶ Pi daemon localhost:5001
Ops laptop ──Tailscale──▶ Pi SSH / Coolify :8000
Internet ──Cloudflare Tunnel + Access──▶ (only if deliberately exposed, e.g. a machine health path)
```

An HTTPS-served POS can't call `http://` on the LAN (mixed content), so the LAN hop needs TLS
too: Caddy reverse-proxies to the daemon on localhost, with a locally-trusted mkcert cert whose
root CA is installed on every POS device. Caddy must not add CORS headers — the daemon emits
them against its own allowlist. Full steps: `nextjs-lan-integration.md`.

## Tailscale

- Appliances join with a **tagged, pre-authorized, single-use auth key**
  (`sudo tailscale up --ssh --authkey <tagged key>`). Tagged nodes have key expiry disabled,
  so the box doesn't drop off the tailnet after the expiry window.
- `--ssh` gives the admin door; still keep sshd key-only.
- Don't confuse tailnet SSH success with password sshd health.
- Never configure an exit node on an appliance — it can break IP allowlists that expect the
  shop's address.

## mDNS vs static IP

- `hostname.local` for ergonomics; it is load-bearing if a client depends on the name (the
  mkcert cert names it, and an offline LAN fallback may call it).
- DHCP reservation for production stability. Two boxes answering to the same `.local` name is
  a confusing afternoon — give each a distinct hostname at flash time.

## Public exposure

Default **deny**. Choose per box:

- **LAN + tailnet only** — a counter peripheral (scale/printer) needs nothing else.
- **Tunnel + Access** — when the cloud must reach the box (e.g. to pull a health or event
  endpoint): one outbound-only cloudflared tunnel per machine, named after the machine, with
  published routes inside it; a path-scoped Access **Service Auth** app on the machine-facing
  path; everything else tailnet-only.
- Human-facing dashboards (Coolify): tunnel + Access email policy.
- Never raw port-forward on the shop router.

## IPv6 cellular test

Verify Docker-published ports and the daemon aren't reachable on public IPv6 from cellular —
same fleet invariant as Hetzner boxes. Test the literal IPv6 address, not just IPv4.

## References

- `cloudflare-specialist` → `zero-trust-tunnels.md`
- `coolify-hetzner-specialist` → `fleet-onboarding.md`
