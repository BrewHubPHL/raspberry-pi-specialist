# Ubuntu Setup (Pi 5)

**Impact:** HIGH  
**Tags:** ubuntu, bootstrap, avahi, tailscale

## OS

Ubuntu 24.04 LTS **64-bit** for Pi — or 64-bit Raspberry Pi OS per Coolify docs.

Ubuntu 26.04 LTS shipped in April 2026 with a Pi 5 image. Before moving a box to it: update the
boot EEPROM first (Ubuntu documents a minimum EEPROM date for the Pi 5 — check it with
`rpi-eeprom-update`, update with `sudo rpi-eeprom-update -a` and reboot), and re-test the whole
peripheral stack (hidapi, CUPS queues, USB serial) on the new kernel before it goes back on the
counter. 24.04 is still supported; there is no rush.

## Bootstrap checklist

```bash
sudo apt update && sudo apt upgrade -y
# Counter peripherals (HID scale + CUPS label printer):
sudo apt install -y python3 python3-pip python3-venv \
  cups cups-client libhidapi-dev libhidapi-hidraw0 udev wget avahi-daemon
sudo usermod -aG lpadmin,plugdev "$USER"     # CUPS admin + HID access without root
# Serial (RS-485) boxes instead: python3-venv udev + `dialout`; disable ModemManager
# Log out and back in (or reboot) so the new groups apply.
```

Put the package set, group memberships, udev rules and the systemd unit in one idempotent
`setup.sh` in the repo, so a re-flashed box comes back identical.

## Ubuntu-on-Pi gotchas

- **Imager customisation goes through cloud-init.** Before ejecting, check the boot partition's
  `user-data` carries your hostname and SSH key. Editing `user-data` after first boot does
  nothing unless you also change `instance-id` in `meta-data` — or just re-flash.
- First boot runs cloud-init and `unattended-upgrades`; the first `apt` may hit the dpkg lock.
  Wait for it — don't delete the lock file.
- Check `/etc/apt/sources.list.d/ubuntu.sources` lists `-updates` as well as `-security`;
  some Imager-written images have shipped without it.
- `vcgencmd` is a Raspberry Pi OS package and isn't on Ubuntu; ModemManager **is** on Ubuntu
  by default (disable it on serial boxes).
- `dmesg` needs `sudo` on Ubuntu 24.04.

## Tailscale (appliances)

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --ssh --authkey <tagged, pre-authorized, single-use key>
```

Tagged nodes have key expiry disabled, so the appliance doesn't fall off the tailnet. Never
configure an exit node on it. See `fleet-networking.md`.

## mDNS

`avahi-daemon` (on by default in Ubuntu) → `hostname.local` (e.g. `edge-pi.local`). DHCP-reserve
the MAC at the router for a stable LAN IP fallback. Give every box a distinct hostname at flash time.

## Python venv

Create the venv next to the code your setup script installs, not in a hand-made path:

```bash
python3 -m venv ./venv
./venv/bin/pip install -r requirements.txt
```

## Storage

NVMe HAT + SSD preferred; a high-endurance A2 card is the floor. See `pi5-hardware.md`.

## Firewall

`ufw` on host **does not block Docker-published ports** — same invariant as Hetzner fleet. Control exposure via binding + tunnel, not ufw alone.

## References

- [Ubuntu on Raspberry Pi — install and EEPROM minimums](https://ubuntu.com/hardware/docs/boards/how-to/ubuntu_supported/raspberry-pi/)
- [Coolify Raspberry Pi OS guide](https://coolify.io/docs/knowledge-base/how-to/raspberry-pi-os)
