# Glossary

| Term | Definition |
|------|------------|
| **Edge node** | Pi running shop-local HTTP services |
| **mDNS** | `.local` hostname resolution via avahi |
| **udev** | Linux device permission rules for USB HID and serial |
| **CUPS** | Linux printing system for Zebra queues |
| **RAW queue** | CUPS queue with no driver (`-m raw`); the file (e.g. ZPL) goes straight to the printer |
| **ZPL** | Zebra's native label language (`^XA` … `^XZ`) |
| **Mixed content** | An HTTPS page fetching `http://` — blocked by browsers |
| **mkcert** | Tool that makes a local CA and locally-trusted certs |
| **RS-485** | Differential serial bus used by lock-control boards |
| **dialout** | Linux group that owns serial devices (`/dev/ttyUSB*`) |
| **Open grant** | Signed, expiring, single-use token a Pi can verify offline to open one door |
| **ARM64** | 64-bit ARM — required for modern Node/Docker on Pi |
