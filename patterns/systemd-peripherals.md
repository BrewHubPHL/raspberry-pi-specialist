# systemd & Peripherals

**Impact:** HIGH  
**Tags:** systemd, udev, cups

## systemd unit

```ini
# /etc/systemd/system/edge-api.service
[Unit]
Description=Shop edge API
After=network-online.target

[Service]
Type=simple
User=pi
WorkingDirectory=/opt/shop-pi
EnvironmentFile=/opt/shop-pi/.env
ExecStart=/opt/shop-pi/venv/bin/python scale_server.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now edge-api.service
```

## udev (HID scale)

```
# /etc/udev/rules.d/90-dymo-scale.rules
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="0922", MODE="0660", GROUP="plugdev"
```

Reload: `sudo udevadm control --reload-rules && sudo udevadm trigger`

## CUPS printer

```bash
lpstat -p
# Set ZEBRA_PRINTER_NAME to queue name in env
```

## Logs

`journalctl -u edge-api.service -f`

## References

- systemd.service man page
