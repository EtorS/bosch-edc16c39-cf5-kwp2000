# Protocol Compatibility Matrix & Common Pitfalls

Every entry below was verified live on **Bosch EDC16C39 CF5/EOBD** (Alfa Romeo 159 MY2011 2.0 JTDm `939B4000`, K-Line Pin 7).

---

## 1. Why Standard OBD-II / UDS CAN / Mode `22` Queries Fail

| Tested Method | Protocol / Header | Observed ECU Response | Verdict |
| :--- | :--- | :--- | :--- |
| **KWP2000 Mode `21` (Physical)** | K-Line `ATSP5` · `ATSH8110F1` + `1081` | `179` positive LIDs (`61 <LID> ...`), DTCs `1800FF00`/`14FF00` | **WORKS (Native ECU protocol)** |
| **EOBD Mode `01` DPF/EGT PIDs** (`013C`, `0178`, `017A`, `017C`) | K-Line `ATSP5` · `ATSHC133F1` | **`7F 01 12`** (*subFunctionNotSupported*). Supported PIDs `0100` = `98 3B 00 11` | **Not implemented by ECU** |
| **UDS over CAN 29-bit Mode `22`** (`2218E4`, `22380B`, `2218BA`) | CAN `ATSP7` (`DA10F1` / `18DA10F1`) | **`CAN ERROR`** | **No engine diagnostics on CAN** |
| **Mode `22` over K-Line** | K-Line `ATSP5` · `ATSH8110F1` + `1081` | **`7F 22 11`** (*serviceNotSupported*) | **Not implemented by ECU** |
| **EOBD Mode `01` Fuel Level (`012F`)** | K-Line `ATSP5` · `ATSHC133F1` | **`41 2F <A>`** (formula **`A * 100 / 153`**) | **WORKS** *(only in EOBD session, not `1081`)* |

> **Note on other modules:** On the Alfa 159 (Type 939), the **engine ECU** uses K-Line Pin 7, whereas other vehicle modules (Body Computer, ABS, Airbag, Xenon, Climate) reside on separate CAN or dedicated K-Line pins requiring appropriate adapter wiring/switching (e.g., AlfaOBD / MultiECUScan).

---

## 2. Third-Party App Behavior on EDC16C39 CF5 (K-Line)

| App / Plugin | K-Line DPF Support | Notes |
| :--- | :---: | :--- |
| **AlfaOBD** (`Diesel Bosch EDC16 CF5`) | **Full** | Native KWP2000 Mode `21` & service routines; used as the 1:1 ground-truth reference for this repository. |
| **Torque Pro** | **EOBD only (No DPF)** | Cannot read Mode `21` DPF PIDs on ISO 14230-4 due to: (1) **session mutual exclusion** between `C133F1` (standard EOBD gauges) and `8110F1` (`1081`), and (2) **internal parser limitation** where valid `61 <LID>` replies display as `[No response]` regardless of `ATH0/1`, `ATS0/1`, or equation. Standard EOBD gauges and Custom PID `012F` (`A*100/153`) work fine. |
| **Advanced EX for FIAT (Torque plugin)** | **Incompatible** | Targets CAN-based FCA models (500, Bravo, Giulietta, MiTo, Punto, etc.) — does not support K-Line 159 EDC16C39. |
| **Car Scanner Pro** | **EOBD only** | Works on generic `Alfa Romeo OBD-II / EOBD` profile; no native K-Line EDC16C39 CF5 DPF profile. |
| **AlfaDPF** | **Broken on Android 15+/17** | Crashes immediately on startup (`MainService.onCreate` → `MissingForegroundServiceTypeException`). |

---

## 3. Detailed Notes on Verified Formula Corrections

If you have seen conflicting formulas on automotive forums, here are the ones explicitly disproved and corrected via live driving logs and AlfaOBD cross-checks:

1. **DPF Clogging (`21CD` / `21F8[13..14]`):**
   - *Wrong (common guess):* `21F8[0..1] * 100 / 65535` (stays frozen at `~41.2%` / `0x6976` forever) or `215A` (which is MAP sensor raw, not DPF).
   - *Verified:* **`21F8[13..14]` = `21CD`**, formula **`u16 * 1000 / 65535`** (`0–1000%` scale; e.g., `0x1B16` = `6934` → `105.806%`, matching AlfaOBD to `0.0001%`).
2. **Vehicle Speed (`2131`):**
   - *Wrong:* `u16 * 0.01` (overestimates by `+28%`) or `21F0[2..3]` (stays `0x0000` while driving) or `21F1[2..3]` (accelerator pedal `213E`).
   - *Verified:* **`2131`**, Bosch Q9.7 fixed-point **`u16 / 128`** (`0.0078125` km/h/bit). Integrating `2131 / 128` over 200+ km matches the ECU odometer (`2103`) within `+0.2%..+0.4%` and matches true GPS speed.
   - *Engine-off quirk:* when `RPM == 0`, the ECU consistently returns a residual `~2 km/h` ghost value (`35/35` observed samples); coerce readings `≤ 3 km/h` to `0` whenever `RPM < 100`.
3. **Interrupted Regenerations (`21FC`) vs Live Regeneration Progress (`21D9`):**
   - *Wrong:* reading `21D9` as interrupted regeneration count (both are `0` at rest when no regen has been interrupted, causing confusion!).
   - *Verified:* **`21FC` (`u8`)** is the counter for regenerations interrupted by key-off (increments `0 → 1` on abort and resets back to `0` upon completing the next regeneration). **`21D9` (`u16`)** is **`Time of regeneration`** (live regeneration progress), formula **`u16 * 100 / 65535`** (`%`) — verified end-to-end climbing linearly from `0x01E4` (`0.74%`) to `0xFFFF` (`100.00%`) over `~490 s` (max `654.5 °C`, clogging `110.1% → 11.3%`) and resetting immediately to `0x0000` on completion.
4. **OBD-II Fuel Level (`012F`):**
   - *Wrong:* standard OBD-II `A * 100 / 255` (reads ~40% too low).
   - *Verified:* **`A * 100 / 153`**.
   - *Key-off quirk:* querying `012F` during ignition shutdown / engine-off can return **`41 2F 00` (`0.0%`)** instead of a timeout/error. Sample `012F` only while the engine is running (`RPM ≥ 400`) and ignore `≤ 1.0%` values to avoid false refuel triggers on the next startup.
