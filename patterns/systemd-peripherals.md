# systemd & Peripherals

**Impact:** HIGH  
**Tags:** systemd, udev, cups, serial

## systemd unit

Illustrative shape — names and paths are placeholders; the hardening lines are the point.

```ini
# /etc/systemd/system/edge-api.service
[Unit]
Description=Shop edge API
After=network-online.target
Wants=network-online.target
# Rate-limit restarts. These two keys belong in [Unit], not [Service].
StartLimitIntervalSec=60
StartLimitBurst=5

[Service]
Type=simple
User=edge
WorkingDirectory=/home/edge/app
# Leading "-" = optional: the service still starts without the file.
EnvironmentFile=-/home/edge/app/.env
ExecStart=/home/edge/app/venv/bin/python scale_server.py
Restart=on-failure
RestartSec=5
MemoryMax=256M
CPUQuota=50%
# Keep the peripheral daemon alive under memory pressure.
OOMScoreAdjust=-500
StandardOutput=journal
StandardError=journal
SyslogIdentifier=edge-api

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now edge-api.service
```

- systemd has no trailing comments: `#` only starts a comment at the beginning of a line.
- Generate the unit from your setup script with the real checkout path and venv, rather than
  hand-maintaining a second copy that drifts.
- Secrets that must exist (a door controller's) belong in a root-owned `0600` file such as
  `/etc/<app>/<app>.env`, referenced **without** the `-`, so a missing file fails loudly.
- Run as a normal user. Grant hardware access through groups — `plugdev` (HID), `lpadmin`
  (CUPS), `dialout` (serial, `Group=dialout`) — not by running as root.
- Use `StateDirectory=` for durable state (spools, used-token stores) instead of writing into
  the checkout.

## udev (HID scale)

```
# /etc/udev/rules.d/90-dymo-scale.rules
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0922", MODE="0660", GROUP="plugdev"
SUBSYSTEM=="usb",    ATTRS{idVendor}=="0922", MODE="0660", GROUP="plugdev"
```

Reload: `sudo udevadm control --reload-rules && sudo udevadm trigger`, then re-plug. Check
`ls -l /dev/hidraw*` shows group `plugdev`. If it is still `root:root 0600`, the rule isn't
applying — fix that before moving the unit off root.

## udev (RS-485 / USB serial)

Pin the adaptor to a stable symlink keyed on vendor + product; see
[rs485-locker-controller.md](rs485-locker-controller.md).

## CUPS printer

```bash
lpstat -p
# Set ZEBRA_PRINTER_NAME to the queue name in env (RAW queue for ZPL — see python-edge-services.md)
```

## Logs

`journalctl -u edge-api.service -f` (or `journalctl -t <SyslogIdentifier>`)

## References

- [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) ·
  [systemd.resource-control](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html)
