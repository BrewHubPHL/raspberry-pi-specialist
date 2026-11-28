# RS-485 Locker Controller (KERONG KR-NCU16L)

**Impact:** CRITICAL  
**Tags:** rs485, serial, pyserial, dialout, kerong, locker, grants

A Pi that opens doors is a different appliance from a Pi that reads a scale.
Reads may degrade; **door opens are writes and fail closed.** This pattern covers a
bank Pi driving KERONG **KR-NCU16L** lock-control boards over RS-485. Status: the
codec and controller shape below follow the vendor's NCU16L manual (V1.0, 2025-03-20)
and mocks. Treat the hardware-behaviour claims as "from the manual" until they have been
bench-verified on a real NCU16L (see "Bench checks to run first").

## Topology: one Pi per bus, one bus per bank

```
Bank Pi ──USB──▶ KR-RS485 adaptor ──A/B + GND──▶ board ──CU OUT→CU IN──▶ board … (4 boards)
   │                                                (RS-485 daisy chain, NOT Ethernet)
   └─ HTTP :5002 (controller service) ──▶ cloud pulls events / pushes opens
```

- **Separate box from the scale/printer Pi.** USB tops out around 5 m and the
  lock-to-board line is capped at 5 m, so the controller lives in the cabinet's
  electronics bay. Don't put the scale, the printer and the lock bus on one Pi.
- **One bank = one RS-485 bus = one adaptor = one Pi.** Two banks means two Pis.
- **Wired Ethernet, not Wi-Fi** — it is a fixed install in a metal enclosure.
- **UPS on both the Pi and the 24 V lock supply.** Latches fail locked, so a power blip
  without a UPS locks every renter out.

## Board facts (NCU16L manual V1.0)

| Fact | Value |
|------|-------|
| Bus | RS-485, **19200 8N1**, via the KR-RS485 USB adaptor — not TCP |
| Locks per board | **16** (lock index 0-15 on the wire, 1-16 in code and grants) |
| Address | rotary dial = board address. One byte packs both: high nibble = dial, low nibble = lock. The nibble caps the protocol at **dials 0-9** although the dial goes to 15 |
| Boards per bus | **4** per bank, each bank on its own dial range |
| Broadcast | `ADDR 0xF0`, **reads only**; each board answers in turn with `ADDR = dial << 4` |
| Power | 8-24 V DC; drive cutoff 1.5 A @ 24 V; one lock at a time, ≥ 800 ms between locks |
| Unlock pulse | default 550 ms, settable in 10 ms steps; the board writes it to flash — **wait ≥ 500 ms** after a set |

## Command allowlist — refuse at the codec, not in the UI

The codec only has builders for allowed frames. A refused command is impossible to
form, not merely discouraged.

| Code | Meaning | Driver |
|------|---------|--------|
| `0x30` → `0x35` | status of one board (hook + IR bitmaps) | yes |
| `0x31` | unlock one lock — **no reply frame** | yes, never broadcast; confirm by re-polling the hook bit |
| `0x32` → `0x36` | status of every board (broadcast `F0`) | yes — the poller sends one broadcast per tick, not 4 × `0x30` |
| `0x37` → `0x38` | get / set unlock time | get may broadcast; set is per board only |
| `0x3A` | short / open-circuit diagnostics | yes |
| `F5 B6` | firmware version (second, `0xF5`-framed protocol) | yes — the only `0xF5` frame with a builder |
| `0x33` | **open all 16 locks** | **refused** — one-door rule: no action may open a compartment that isn't the customer's |
| `0x39` | delay-unlock set | **refused** — write-only, keep the board default |
| `F5 B5` | **OTA — erases the board firmware** | **refused** — no builder exists |

Unlock confirmation: `0x31` returns nothing, so the client polls status until the hook
bit flips (`unlock_and_confirm`). If it never confirms, the open endpoint returns an
error (502) — **never a quiet false success.** The board is deaf while it drives a
pulse, so a status poll fired straight after an unlock may time out; ride it out, don't
shorten the timeout.

## Serial on Linux

- Run the unit with **`Group=dialout`** and add the service user to `dialout`. No root.
- **Pin the adaptor to a stable symlink** with a udev rule (`SUBSYSTEM=="tty"`,
  `SYMLINK+=`, `GROUP="dialout"`, `MODE="0660"`). `/dev/ttyUSB0` is assignment-ordered;
  plug in a console cable and the bus becomes `ttyUSB1`.
- **Key the rule on vendor + product, not serial number**, so a spare adaptor works
  during the outage it exists for.
- **Disable ModemManager** (installed by default on Ubuntu). It writes AT commands into
  every new USB serial device for seconds after plug-in and corrupts the first frames.
- **pyserial** in a venv — the only runtime dependency. An unset serial port should run
  the service against a mock bus (bench mode), not crash-loop.
- Official PSU only: the Pi 5 current-limits USB under a weak supply, and the whole lock
  data path is a USB port. `vcgencmd` is absent on Ubuntu; check
  `dmesg | grep -i -E 'voltage|throttl'`.

## Wiring traps

- ⚠️ **CU IN / CU OUT RJ45 jacks are RS-485 daisy-chain ports, not Ethernet. Never patch
  them into a switch or router.**
- RS-485 run: twisted pair (Cat5e/6), one pair for A/B plus a GND conductor.
- The IR emitter feed goes on the `IR_PWR` seats beside the RJ45 jacks. The XH seats by
  the power terminal are power *inputs*; feeding IR from there reads "occupied" forever.
- ⚠️ **TEST button:** a click fires an unlock test; a **3 s hold factory-resets** the board.
- With the RS-485 connector back-powering board logic from USB 5 V, losing 24 V kills the
  drive rail but not comms: the board still answers while unable to open anything.

## Controller service shape

| Endpoint | Auth | Notes |
|----------|------|-------|
| `GET /healthz` | none | liveness; `ok:false` whenever a configured board is unreachable (that is the paging condition) |
| `GET /status` | `X-Pi-Auth` | per-board `locked[16]` / `occupied[16]` |
| `POST /open` | `X-Pi-Auth` | staff/cloud open of one `{board, lock}` |
| `POST /grant/open` | signed grant | customer LAN fallback; rate-limited per IP; single-use |
| `GET /events?since=N` | `X-Pi-Auth` | custody events, pulled by the cloud with its own cursor |

- **Writes fail closed:** `/open` without the shared secret and `/grant/open` without the
  grant secret return **503**, never warn-through. Compare secrets with `hmac.compare_digest`.
- **Configure the expected dials** (for example an env var listing them). A listed board missing from
  the broadcast reply three times running is `board_offline`; a board that answers but
  isn't listed is a mis-set dial or the other bank's cable — fix the hardware, not the env.
- **Events are pulled, not pushed:** an append-only JSONL spool with fsync per event and a
  monotonic `seq`. Custody records are compliance evidence — delay is fine, loss is not.
  This is why the bank Pi wants NVMe/SSD (a high-endurance A2 card is the floor).

## Offline grant verification

The cloud mints a signed, expiring, single-use open grant at parcel check-in. The normal
open is cloud-mediated; if the phone can't reach the cloud, it posts the **same grant**
to `/grant/open` on the shop LAN and the Pi verifies it **locally, with no internet**:

- HMAC-SHA256 over the payload, constant-time compare — the signature is the only trust anchor.
- Expiry with a small clock-skew leeway.
- Shape checks: board must be a real dial, lock within 1-16 — enforced on **both** the
  minting and the verifying side.
- Replay: the Pi keeps a used-`jti` store; a `jti` burns **only when its open confirms**.
- The two implementations (cloud minter, Pi verifier) are a cross-language wire contract:
  pin them with **shared test vectors** and change both in the same PR.

## Bench checks to run first

Record these on the first real NCU16L before the cabinet goes in the wall:

- Hook-bit polarity (NO vs NC hook-switch wiring) — keep it a single flip-switch constant.
- What `0x3A` open-circuit flags mean at idle (the manual's idle example reads every port open).
- Inter-board reply gap on a four-board broadcast (tune the transport's quiet window before
  blaming a "missing" tail board).
- Per board: firmware version and unlock time, written into the bank's as-built notes.
  Mixed firmware across a bank = mixed stock; ask the vendor.

## References

- [systemd-peripherals.md](systemd-peripherals.md) — unit hardening
- [fleet-networking.md](fleet-networking.md) — tunnel + Access for the controller's health endpoint
