---
name: raspberry-pi-specialist
description: Raspberry Pi 5 edge deployments — Ubuntu ARM64, Python HTTP services, LAN integration with Next.js, Coolify, Tailscale, USB peripherals, and sovereign shop hardware.
version: "1.0.0"
tags:
  - raspberry-pi
  - pi5
  - arm64
  - edge
  - python
  - coolify
  - iot
  - rs485
when_to_use:
  - Bootstrapping Pi 5 as a fleet edge node (scale, printer, sensors)
  - Driving RS-485 lock-control boards (KERONG KR-NCU16L) from a bank Pi
  - Writing small Python HTTP daemons consumed by Next.js on the LAN
  - Running Coolify or Docker workloads on ARM64 Pi
  - Configuring systemd, udev, mDNS, and Tailscale on shop hardware
  - Securing Pi APIs with shared secrets and CORS allowlists
invocation_examples:
  - "Design a Pi HTTP service for USB scale polling with stable weight semantics"
  - "Wire Next.js POS to poll Pi weight endpoint safely"
  - "Can this Node app run on Pi 5 via Coolify or should it stay on Workers?"
  - "Harden brewhub-pi.service for reboot and HID permissions"
disable-model-invocation: true
---

# Raspberry Pi Specialist

Edge hardware guidance for **Raspberry Pi 5** (and Pi 4 4GB+) in a sovereign shop/fleet. Covers **Python microservices**, optional **Coolify**, and **Next.js LAN clients** — not cloud-only thinking.

## Overview

### Progressive disclosure map

| Need | Load |
|------|------|
| Pi 5 / ARM constraints | `patterns/pi5-hardware.md` |
| Ubuntu + bootstrap | `patterns/ubuntu-setup.md` |
| Python edge HTTP API | `patterns/python-edge-services.md` |
| Next.js ↔ Pi client | `patterns/nextjs-lan-integration.md` |
| systemd + udev | `patterns/systemd-peripherals.md` |
| Coolify on Pi (optional) | `patterns/coolify-on-pi.md` |
| Tailscale / tunnel | `patterns/fleet-networking.md` |
| RS-485 locker controller | `patterns/rs485-locker-controller.md` |
| Mistakes | [anti-patterns.md](anti-patterns.md) |
| Abstract wiring | [examples/brew-hub-integration.md](examples/brew-hub-integration.md) |
| Links | [references/official-docs-links.md](references/official-docs-links.md) |

---

## Core Principles

### 1. Pi is an edge actor, not SSOT

Weights, print jobs, and sensor reads are **inputs** — pricing, inventory, and labels' business truth stay on server/Postgres.

### 2. LAN-first, tunnel-second

Prefer `*.local` mDNS or Tailscale mesh for ops; public exposure only via Cloudflare Tunnel + Access (`cloudflare-specialist`).

### 3. ARM64 only

64-bit OS (Ubuntu 24.04 or 64-bit Raspberry Pi OS). Avoid 32-bit userland for Node 20+ and Docker stacks.

### 4. Auth on every Pi endpoint in prod

`X-Pi-Auth` shared secret + CORS allowlist — unset secret = dev-only.

### 5. systemd owns restart policy

Hardware daemons run as units with `Restart=on-failure`, not naked `nohup`.

---

## Integration with Other Specialists

| Skill | Handoff |
|-------|---------|
| `nextjs-specialist` | Client hooks polling Pi; never trust weight for billing without server verify |
| `python-ai-agents-specialist` | If Pi runs Python agents — same tool/HMAC rules |
| `coolify-hetzner-specialist` | Heavy apps on Hetzner; Pi for physical edge |
| `cloudflare-specialist` | `cloudflared-linux-arm64`, tunnel routes |
| `capacitor-mobile-specialist` | POS on iPad hits Pi over shop LAN, not public internet |

---

## Book-to-skill

`references/book-summaries/` — validate with `node scripts/validate-skill.mjs`.
