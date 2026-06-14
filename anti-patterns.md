# Anti-Patterns

### ❌ Using Pi weight as final shipping charge without server verification
Edge sensor input — recompute on API.

### ❌ `PI_SHARED_SECRET` unset in production
Auth disabled — LAN sniffing risk.

### ❌ `/print` fetches arbitrary URLs
SSRF — host allowlist only.

### ❌ 32-bit OS for Node 20+ / Coolify
Use ARM64.

### ❌ Coolify + ADK brain on 2GB Pi
OOM — keep brain on Hetzner.

### ❌ Public port-forward to Pi :5001
Tunnel + Access or LAN-only.

### ❌ Trusting ufw to block Docker ports
Docker bypasses ufw.

### ❌ SD card only for Docker workloads
Wear and corruption — use SSD.

### ❌ Polling /weight at 10ms from 20 iPads
Rate-limit client polling; one modal at a time.
