# KWP2000 Protocol Lifecycle & Fast K-Line Tuning (`STN11xx` / `ELM327`)

This guide documents the exact initialization, session management, teardown, and high-speed K-Line polling strategy verified live on **Bosch EDC16C39 CF5** (`K-Line Pin 7`, `10.4 kbaud`, ECU `0x10`) using an **OBDLink LX (`STN1155 v5.6.19`)**.

---

## 1. Base Adapter Initialization

Before opening either an EOBD or physical KWP2000 session:

```text
ATZ       # Hardware reset (wait ~350 ms)
ATE0      # Echo OFF
ATL0      # Linefeeds OFF
ATS0      # Spaces OFF (compact hex frames)
ATH0      # Headers OFF
ATAT1     # Standard adaptive timing
ATST64    # 400 ms response timeout (100 * 4 ms) — safe for Fast Init & long blocks
ATSP5     # Force ISO 14230-4 KWP2000 Fast Init (10.4 kbaud, K-Line Pin 7)
```

---

## 2. Optional One-Shot EOBD Session (Fuel Tank Level `012F`)

Because EOBD functional addressing (`C133F1`) and physical KWP2000 (`8110F1`) are **mutually exclusive**, read any standard EOBD PIDs (such as fuel level `012F`) **once at startup** before entering the physical KWP2000 session:

```text
ATPC          # Ensure clean bus state (wait ~250 ms)
ATSHC133F1    # EOBD functional header
0100          # Fast Init + supported PIDs -> BUS INIT: OK 4100983B0011
012F          # Fuel level -> 412F<A>  (Fuel % = A * 100 / 153)
```

> **Notes:** On the Alfa 159 2.0 JTDm, `012F` full scale is **`153` (`0x99`)**, not the OBD-II standard `255`. If `012F` is polled mid-session (by temporarily switching back from KWP2000 to EOBD), only trigger it while the engine is running (`RPM ≥ 400`) and discard `≤ 1.0%` readings, as querying during ignition key-off can return `41 2F 00` (`0.0%`).

---

## 3. Opening the Physical KWP2000 Diagnostic Session

If transitioning from an active EOBD session, always send `82` (StopCommunication) first:

```text
82            # Stop previous session (wait ~200 ms) -> C2
ATPC          # Close protocol (wait ~250 ms)
ATSH8110F1    # Physical header: format=0x81, target=0x10 (Engine ECU), source=0xF1 (Tester)
ATFI          # ISO 14230 Fast Init -> BUS INIT: OK
1081          # StartDiagnosticSession (Default/Standard) -> 5081
```

### Keep-Alive (`TesterPresent`)
If your client stops sending Mode `21` requests for more than a couple of seconds, send **`3E`** (expect **`7E`**) to prevent the ECU from closing the `1081` session.

---

## 4. Fast K-Line Optimization (`6.1 – 6.2 cmd/s` Sustained)

Standard ELM327 K-Line polling is often limited to ~`1–2 cmd/s` due to three bottlenecks:
1. **Payload length overhead:** at `10.4 kbaud` (~`1 ms/byte` on wire plus ECU inter-byte spacing), EDC16C39 exhibits roughly **`~11.5 ms` per payload byte**. Reading a 14-byte composite block (`21F1`) or 13-byte block (`21F3`) costs ~`100–110 ms` more than reading a 2-byte single LID (`2130`, `2131`, `2159`).
2. **Waiting for additional frames (`ATST`):** after receiving the ECU's reply, ELM327/STN waits until the `ATST` timeout expires in case another ECU responds.
3. **KWP2000 `P4` inter-byte transmit delay:** ISO 14230 specifies a conservative default `P4 = 5 ms` between transmitted request bytes (`~20 ms` wasted per request).

### Step-by-Step Safe Acceleration (Auto-Probed)

Once `1081` returns `5081`:

1. **Tighten adaptive timing as a fallback safety net:**
   ```text
   ATAT2     # Aggressive adaptive timing
   ATST14    # 80 ms timeout (20 * 4 ms)
   ```
2. **Probe 1 — Trailing single-frame response count hint (`1`):**
   Send `21301` instead of `2130`. The trailing `1` tells ELM327/STN to return immediately after receiving **1** response frame, eliminating the `ATST` wait completely.
   - If `21301` returns a valid `6130<2B>` frame → enable trailing `1` for all single-frame Mode `21` reads (`21<LID>1`).
3. **Probe 2 — Volatile `STIP4 1` (STN11xx / OBDLink adapters only):**
   Reduces KWP2000 `P4` inter-byte TX timing from `5 ms` down to `1 ms` (volatile — never written to NVM):
   ```text
   STIP4 1   # Expect OK
   21301     # Verify ECU still responds cleanly
   ```
   - If `STIP4 1` fails or the ECU stops responding, immediately revert with `STIP4 5`.

### Verified Live Benchmark (`STN1155 v5.6.19` + Bosch EDC16C39 CF5)
- Both probes (`hint '1'` + `STIP4 1`) confirmed active by the ECU with **zero session drops**.
- Measured sustained throughput: **`6.1–6.2 cmd/s`** (both ignition ON and engine idling).
- Using a 5-step hot loop (`2130` → `2131` → `2130` → `2131` → `2159`):
  - **RPM (`2130`):** `2.5 Hz`
  - **Vehicle Speed (`2131`):** `2.5 Hz`
  - **Boost Measured (`2159`):** `1.2 Hz`

---

## 5. Recommended Multi-Tier Polling Scheduler

To keep gauges responsive without starving DPF or diagnostic data on a `10.4 kbaud` bus:

| Tier | Cadence | Commands | Data |
| :--- | :--- | :--- | :--- |
| **Hot Loop** | Continuous (`~6.1 cmd/s`) | `2130`, `2131`, `2159` (2 B each) | RPM (`2.5 Hz`), Speed (`2.5 Hz`), Measured Boost (`1.2 Hz`) |
| **DPF Live** | Every `5 s` (`2.5 s` during regen); `21D9` every `3 s` when DPF `≥ 450 °C` or regen active | `21F8` (15 B), `21D9` (2 B) | DPF Clogging (`[13..14]`), Temp (`[4..5]`), ΔP (`[8..9]`), ΔP mV (`[10..11]`), State (`[12]`), Regen Progress `0–100%` (`21D9`) |
| **Medium** | 1 block every `~3.5 s` (round-robin) | `21F2`, `21F0`, `21F1` | Coolant/Fuel/IAT, Battery V, Pedal %, Rail target |
| **Odometer** | Every `30 s` | `2103` | ECU Odometer (0.1 km) |
| **Dynamic Slow** | 1 LID every `~6 s` (round-robin) | `2121`–`2124`, `21D4`, `21FB`, `21FC` | Injector corrections (1–4), km since regen, total & interrupted regens |
| **Static Slow** | Once at connect + every `~60 s` | `21B1`, `21D6`, `21D7`, `21D8`, `21E0`, `21DA`, `21DC`, `21DF`, `21BD` | Baro pressure, DPF averages, oil service counters, engine hours |

---

## 6. Clean Teardown & Timing Restoration (Important!)

Always restore conservative timing **before** sending DTC commands (`1800FF00` / `14FF00`), switching sessions, or closing the Bluetooth/serial connection — otherwise the next `ATFI` / `0100` may fail with `BUS INIT: ERROR`:

```text
STIP4 5   # Restore default KWP2000 P4 = 5 ms (if STN11xx fast mode was enabled)
ATAT1     # Restore standard adaptive timing
ATST64    # Restore 400 ms timeout
82        # StopCommunication -> C2
ATPC      # Close protocol
          # Wait ~300 ms before closing Bluetooth RFCOMM socket
```

> **Bluetooth SPP note (OBDLink LX):** Only **one** Bluetooth SPP client can connect at a time. After disconnecting, allow `~3–4 s` for the adapter's RFCOMM stack to release before reconnecting.
