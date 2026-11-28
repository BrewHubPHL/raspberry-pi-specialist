# Anti-Patterns

### ❌ Using Pi weight as final shipping charge without server verification
Edge sensor input — recompute on API.

### ❌ `PI_SHARED_SECRET` unset in production
Reads warn-through with auth disabled — LAN sniffing risk. State-changing verbs must refuse (503), not
skip auth: an `if SECRET and header != SECRET` check fails open.

### ❌ `/print` that only needs an authenticated caller
The browser-bundle token is public. `/print` must 503 until the secret **and** a non-wildcard
`ALLOWED_ORIGINS` are set.

### ❌ Comparing secrets with `==`
Use `hmac.compare_digest`.

### ❌ `/print` fetches arbitrary URLs
SSRF. A host allowlist alone isn't enough: HTTPS only, no redirects followed, host must resolve to
a public IP (no RFC1918 / loopback / link-local / metadata), size cap, `%PDF-` / `^XA…^XZ` magic
check, generic client errors.

### ❌ Pointing the print daemon at the driverless auto-created CUPS queue
Use the RAW queue for ZPL or a driver queue for PDF — and make it match the label format bought upstream.

### ❌ `http://` Pi URL behind an HTTPS POS
Mixed content — the browser blocks it. Caddy + mkcert, CA trusted on every POS device.

### ❌ CORS headers added in the TLS reverse proxy
A proxy `Access-Control-Allow-Origin "*"` overrides the daemon's allowlist.

### ❌ Copying `rootCA-key.pem` off the Pi
Anyone with it can mint certs every POS device trusts.

### ❌ 32-bit OS for modern Node / Coolify
Use ARM64.

### ❌ Coolify + ADK brain on 2GB Pi
OOM — keep brain on Hetzner.

### ❌ Public port-forward to Pi :5001
Tunnel + Access or LAN-only.

### ❌ Trusting ufw to block Docker ports
Docker bypasses ufw.

### ❌ SD card only for Docker workloads or fsync-heavy spools
Wear and corruption — use NVMe/SSD; high-endurance A2 card as the floor.

### ❌ Polling /weight at 10ms from 20 iPads
Rate-limit client polling; one modal at a time.

### ❌ Plugging lock-board CU IN / CU OUT jacks into a router
They are RS-485 daisy-chain ports, not Ethernet.

### ❌ A codec that can form "open all" or OTA frames
Refuse `0x33` (one-door rule) and the firmware-erasing OTA command at the frame builder.

### ❌ Reporting an unlock as done without re-polling the latch
The unlock frame has no reply; confirm via status or return an error.

### ❌ Serial port as `/dev/ttyUSB0` with ModemManager running
Pin a vendor+product udev symlink and disable ModemManager.

### ❌ Scale, printer and a remote lock bus on one Pi
Cable length decides: one controller Pi per bus, in the cabinet.
