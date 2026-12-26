# Bosch EDC16C39 CF5 — KWP2000 (K-Line) Diagnostic Protocol & LID Reference

> **Verified live reverse-engineering documentation** for **Bosch EDC16C39 CF5/EOBD** diesel ECUs communicating over **K-Line (ISO 14230-4 KWP2000 Fast Init, 10.4 kbaud)** — including Mode `21` Local Identifiers (LIDs), composite fast-read blocks (`21F0`–`21F8`), DPF telemetry formulas, DTC read/clear commands (`1800FF00` / `14FF00`), and `STN11xx` Fast K-Line tuning.

Built and cross-checked 1:1 against **AlfaOBD** on a stock **Alfa Romeo 159 MY2011 2.0 JTDm 136 CV** (`939B4000`, Euro 5A with DPF & Lambda). Many LIDs and protocol behaviors also apply to other FCA/Fiat/Alfa Romeo/Lancia/Opel/Saab vehicles equipped with K-Line **Bosch EDC16C39** ECUs (always verify offsets on CF4 or different software calibrations).

---

## Target ECU & Bus Specifications

| Parameter | Verified Value |
| :--- | :--- |
| **ECU Family** | **Bosch EDC16C39 CF5/EOBD** (`1.6 / 1.9 / 2.0 JTDm`) |
| **Bosch Hardware / Software ID** | HW `0281017783` · SW `1037515032` · Drawing `51892681` · Variant `9394N` |
| **Diagnostic Bus** | **K-Line (OBD-II Pin 7)** — *No engine diagnostics on CAN (`ATSP7` → `CAN ERROR`)* |
| **Protocol** | **ISO 14230-4 KWP2000 Fast Init** (`ATSP5`, `10.4 kbaud`) |
| **Physical ECU Address** | `0x10` (verified via `ATH1` + `0100` → `86 F1 10 41 00 98 3B 00 11 AC`) |
| **Physical KWP2000 Header** | `8110F1` (Tester `0xF1` → ECU `0x10`) |
| **EOBD Functional Header** | `C133F1` *(mutually exclusive with physical KWP2000 session)* |
| **Diagnostic Session Control** | `1081` → `5081` (Start) · `3E` → `7E` (TesterPresent) · `82` → `C2` (Stop) |
| **Responding Mode `21` LIDs** | **`179`** positive LIDs in `2100`–`21FF` (`50` mapped, see [`data/positive-lids-inventory.csv`](data/positive-lids-inventory.csv)) |

---

## Quick Start (ELM327 / STN11xx Terminal)

Everything (RPM, speed, boost, temperatures, live DPF, DPF counters, oil service, injector corrections, and DTCs) can be read inside a **single unified KWP2000 physical session** without ever switching protocols:

```text
ATZ             # Reset adapter
ATE0            # Echo OFF
ATL0            # Linefeeds OFF
ATS0            # Spaces OFF (optional, easier parsing)
ATH0            # Headers OFF
ATAT1           # Adaptive timing auto1
ATST64          # Timeout 400 ms (safe for Fast Init)
ATSP5           # ISO 14230-4 KWP2000 Fast Init (K-Line)
ATPC            # Close any prior protocol session
ATSH8110F1      # Set physical header to Engine ECU (0x10)
ATFI            # Fast Init -> BUS INIT: OK
1081            # Start Diagnostic Session -> 5081
```

Now query any Mode `21` LID (e.g., `21F8` → `61F8...` for all live DPF telemetry, `2130` → `6130...` for RPM) or DTCs (`1800FF00` → `58...`). Send `3E` (`7E`) periodically if idle to keep the session alive, and close cleanly with `82` → `ATPC`.

> For high-speed polling (**`6.1–6.2 cmd/s`** sustained on STN1155 using `STIP4 1` + response count hint `1`), see **[docs/protocol-and-tuning.md](docs/protocol-and-tuning.md)**.

---

## 1. Composite Fast-Read Blocks (`21F0` – `21F8`)

All multi-byte values are **big-endian** (MSB first). Payload offsets below are **0-indexed bytes after the `61 <LID>` response prefix**.

### `21F8` — Complete Live DPF Telemetry (15 bytes)

Read all live DPF sensors in **one K-Line transaction** (verified 1:1 against AlfaOBD):

| Byte Offset | Equivalent LID | Type | Formula | Unit | Parameter & Notes |
| :---: | :---: | :---: | :--- | :---: | :--- |
| `[0..1]` | — | `u16` | *(do not use)* | — | **Static / trap value** (unchanged across 375+ km and 622 °C regen — **NOT DPF clogging!**) |
| `[2..3]` | — | `u16` | *(do not use)* | — | **Static `0x0000`** even at 622 °C active regen (**NOT live regen progress!**) |
| `[4..5]` | `21C9` | `u16` | `u16 * 0.02 - 40` | `°C` | **DPF Temperature** (`~580–650 °C` during active regeneration) |
| `[6..7]` | `21CA` | `u16` | `raw` | `raw` | DPF temperature sensor raw/ADC |
| `[8..9]` | `21CB` | `u16` | `u16 - 32768` | `mbar` | **DPF Differential Pressure (ΔP)** |
| `[10..11]` | `21CC` | `u16` | `u16 * 5` | `mV` | **DPF ΔP Sensor Voltage** (e.g., `0x0064` → `500 mV` at 0 mbar) |
| `[12]` | `21CE` | `u8` | `enum` | — | **DPF State** (`4` = *Normal clogging*) |
| **`[13..14]`** | **`21CD`** | **`u16`** | **`u16 * 1000 / 65535`** | **`%`** | **True Live DPF Clogging %** *(0–1000% scale; matches AlfaOBD to `0.0001%`!)* |

### Other Composite Blocks (`21F0`, `21F1`, `21F2`, `21F3`)

| Block | Length | Offset | Single LID | Type | Formula | Unit | Parameter |
| :---: | :---: | :---: | :---: | :---: | :--- | :---: | :--- |
| **`21F0`** | 9 B | `[0..1]` | `21BC` | `u16` | `u16 * 0.0005` | `V` | **ECU Battery Voltage** *(Note: `[2..3]` is always `0x0000` in motion — NOT speed)* |
| **`21F1`** | 14 B | `[0..1]` | `2130` | `u16` | `u16 * 0.25` | `rpm` | **Engine Speed (RPM)** |
| | | `[2..3]` | `213E` | `u16` | `u16 * 100 / 65535` | `%` | **Accelerator Pedal Position** *(NOT vehicle speed!)* |
| | | `[4..5]` / `[6..7]` | `213F` / `2140` | `u16` | `raw` | `raw` | Pedal Track 1 / Track 2 (uncalibrated) |
| | | `[8..9]` / `[10..11]` | `21A2` / `21A0` | `u16` | `raw` | `raw` | Fuel Rail Regulator / Measured Rail (uncalibrated) |
| | | `[12..13]` | `21A1` | `u16` | `u16 * 0.02` | `bar` | **Fuel Rail Pressure Target** |
| **`21F2`** | 16 B | `[4..5]` | `2150` | `u16` | `u16 * 0.02 - 40` | `°C` | **Coolant Temperature** (`[6..7]` = `2151` NTC raw) |
| | | `[8..9]` | `2152` | `u16` | `u16 * 0.02 - 40` | `°C` | **Fuel Temperature** (`[10..11]` = `2153` NTC raw) |
| | | `[12..13]` | `2175` | `u16` | `u16 * 0.02 - 40` | `°C` | **Intake Air Temperature (IAT)** (`[14..15]` = `2176` NTC raw) |
| **`21F3`** | 13 B | `[7..8]` | `2158` | `u16` | `u16 - 32768` | `mbar` | **Boost Pressure Target (abs)** |
| | | `[9..10]` | `2159` | `u16` | `u16 - 32768` | `mbar` | **Boost Pressure Measured (abs)** (`[11..12]` = `215A` MAP raw) |

---

## 2. Verified Single LIDs (Mode `21`)

All integers are **big-endian**. Signed values (`s16`) use two's complement.

### Engine, Motion, Turbo & Electrical

| Command | Bytes | Type | Formula | Unit | Parameter & Notes |
| :---: | :---: | :---: | :--- | :---: | :--- |
| **`2130`** | 2 | `u16` | `u16 * 0.25` | `rpm` | **Engine RPM** — fast 2-byte read (preferred over `21F1` in hot loops) |
| **`2131`** | 2 | `u16` | `u16 / 128` | `km/h` | **True ECU Vehicle Speed** — Bosch Q9.7 (`0.0078125` km/h/bit), **NOT** `u16 * 0.01` *(reports `~2 km/h` ghost value at `0 RPM`; clamp `≤ 3 km/h` to `0` when engine off)* |
| **`213E`** | 2 | `u16` | `u16 * 100 / 65535` | `%` | **Accelerator Pedal Position** (`0–100%`) |
| **`2158`** | 2 | `u16` | `u16 - 32768` | `mbar` | **Boost Pressure Target (absolute)** |
| **`2159`** | 2 | `u16` | `u16 - 32768` | `mbar` | **Boost Pressure Measured (absolute)** — relative bar = `(abs - baro) / 1000` |
| **`21B1`** | 2 | `u16` | `u16 - 32768` | `mbar` | **Atmospheric (Barometric) Pressure** — use as `baro` reference for relative boost |
| **`21A1`** | 2 | `u16` | `u16 * 0.02` | `bar` | **Fuel Rail Pressure Target** |
| **`21BC`** | 2 | `u16` | `u16 * 0.0005` | `V` | **ECU Battery Voltage** |
| **`2150`** | 2 | `u16` | `u16 * 0.02 - 40` | `°C` | **Coolant Temperature** |
| **`2152`** | 2 | `u16` | `u16 * 0.02 - 40` | `°C` | **Fuel Temperature** |
| **`2175`** | 2 | `u16` | `u16 * 0.02 - 40` | `°C` | **Intake Air Temperature (IAT)** |
| **`2121`–`2124`** | 2 each | `s16` | `s16 * 0.01` | `mm³/i` | **Injector Corrections (Cylinders 1–4)** — evaluate at warm idle (`≥ 75 °C`) |

### DPF Telemetry & Regeneration Statistics

| Command | Bytes | Type | Formula | Unit | Parameter & Notes |
| :---: | :---: | :---: | :--- | :---: | :--- |
| **`21CD`** | 2 | `u16` | `u16 * 1000 / 65535` | `%` | **DPF Clogging % (Live)** — also in `21F8[13..14]`; commonly exceeds `100%` before regen |
| **`21C9`** | 2 | `u16` | `u16 * 0.02 - 40` | `°C` | **DPF Temperature** — also in `21F8[4..5]` |
| **`21CB`** | 2 | `u16` | `u16 - 32768` | `mbar` | **DPF Differential Pressure (ΔP)** — also in `21F8[8..9]` |
| **`21CC`** | 2 | `u16` | `u16 * 5` | `mV` | **DPF ΔP Sensor Voltage** — also in `21F8[10..11]` |
| **`21CE`** | 1 | `u8` | `enum` | — | **DPF State** (`4` = *Normal clogging*) — also in `21F8[12]` |
| **`21D4`** | 3 | `u24` | `u24 * 0.1` | `km` | **Distance Since Last Regeneration** |
| **`21D6`** | 2 | `u16` | `u16 * 0.02 - 40` | `°C` | **Average Temperature of Last Regenerations** |
| **`21D7`** | 2 | `u16` | `u16` | `km` | **Average Distance Between Regenerations** |
| **`21D8`** | 2 | `u16` | `u16` | `s` | **Average Duration of Last Regenerations** |
| **`21FB`** | 2 | `u16` | `u16` | `count` | **Total Number of Regenerations** |
| **`21FC`** | 1 | `u8` | `u8` | `count` | **Regenerations Interrupted by Key-Off** *(NOT `21D9`! Increments on abort, resets to `0` after next completed regen)* |
| **`21D9`** | 2 | `u16` | `u16 * 100 / 65535` | `%` | **Time of Regeneration (DPF Regeneration Progress)** — verified live (`0x01E4` `0.74%` → `0xFFFF` `100.00%` → `0x0000` over `~490 s`, `110.1% → 11.3%` clogging, max `654.5 °C`) |
| **`21DD`** | 3 | `u24` | `u24 * 0.1` | `km` | **Distance Driven With DPF Warning Lamp On** *(observed `0`, 0.1 km scaling inferred)* |
| **`21D3`** | 2 | `u16` | `u16 * 10` | `km` | **Last DPF Replacement Odometer** |

### Odometer, Oil Service & ECU Identification

| Command | Bytes | Type | Formula | Unit | Parameter & Notes |
| :---: | :---: | :---: | :--- | :---: | :--- |
| **`2103`** | 3 | `u24` | `u24 * 0.1` | `km` | **ECU Odometer** |
| **`21BD`** | 4 | `u32` | `u32 / 60` | `h` | **Engine Operating Hours** (raw value is in minutes) |
| **`21E5`** | 4 | `u32` | `u32 * 0.001` | `km` | **Last ECU Replacement Odometer** |
| **`21E0`** | 2 | `u16` | `u16 * 100 / 65535` | `%` | **Oil Degradation Level** (`100%` = fresh oil) |
| **`21DF`** | 2 | `u16` | `u16 * 10` | `km` | **Distance to Next Oil Change** |
| **`21DC`** | 3 | `u24` | `u24 * 0.1` | `km` | **Odometer at Last Oil Change** |
| **`21DA`** | 1 | `u8` | `u8` | `count` | **Number of Oil Changes** |
| **`2190`** | 17 | `ascii` | `ascii` | `string` | VIN slot *(engine-off only; 17 spaces if unprogrammed)* |
| **`2191`** | 11 | `ascii` | `ascii` | `string` | Fiat/Alfa Drawing Number *(engine-off only, e.g. `51892681`)* |
| **`2192`** | 11 | `ascii` | `ascii` | `string` | Bosch Hardware Number *(e.g. `0281017783`)* |
| **`2194`** | 11 | `ascii` | `ascii` | `string` | Bosch Software Number *(e.g. `1037515032`)* |
| **`2196`** | 6 | `ascii` | `ascii` | `string` | Homologation / Variant Code *(e.g. `9394N`)* |

> **Fuel Tank Level (EOBD Mode `01` only):** Fuel level is **not** in `21F0`–`21F8`. Query **`012F`** in a standard EOBD functional session (`ATSHC133F1`) using **`A * 100 / 153`** (full scale is `153`, not `255`), then switch to `ATSH8110F1` + `1081` for KWP2000 polling. Only sample `012F` with engine running (`RPM ≥ 400`) and discard `≤ 1.0%` readings, as querying during ignition key-off can return `41 2F 00` (`0.0%`).

---

## 3. DTC Read & Clear Commands (Mode `18` / `14`)

On **Bosch EDC16C39 CF5**, the `All DTCs` group identifier is **`FF00`** — **NOT `FFFF`** (which returns Negative Response Code `0x12`):

| Action | Command | Positive Response | Rejected Alternative |
| :--- | :---: | :--- | :--- |
| **Read All DTCs** | **`1800FF00`** | `58 <count:1B> [<dtc:2B><status:1B>]...` (`5800` when clean) | `1800FFFF` → `7F1812` |
| **Clear All DTCs** *(ignition ON, engine OFF only!)* | **`14FF00`** | `54FF00` | `14FFFF` → `7F1412` |

Full decoding rules, worked example (`58010130A4` → `P0130`), and NRC meanings are documented in **[docs/dtc-commands.md](docs/dtc-commands.md)**.

---

## 4. Top 6 Pitfalls That Save Hours of Debugging

1. **DTC group is `FF00`, not `FFFF`:** `1800FFFF` and `14FFFF` return `7F 18 12` / `7F 14 12`. Never silently treat a `7F` negative response as "0 DTCs".
2. **Do NOT read DPF clogging from `21F8[0..1]`:** bytes `[0..1]` (`69 76`) and `[2..3]` (`00 00`) are static traps. The real live clogging % is **`21F8[13..14]` (`21CD`)** with **`u16 * 1000 / 65535`**.
3. **Interrupted regenerations are on `21FC`, not `21D9`:** `21FC` (`u8`) increments when a regen is aborted by key-off (and resets to `0` after the next completed regen); `21D9` (`u16 * 100 / 65535`) is the live regeneration progress (`0–100%`), resetting immediately to `0x0000` on completion.
4. **Vehicle speed `2131` is `u16 / 128` (Q9.7), not `u16 * 0.01`:** using `* 0.01` overestimates speed by `+28%`. With engine off (`0 RPM`), `2131` consistently reports a `~2 km/h` ghost value (clamp `≤ 3 km/h` to `0` when `RPM < 100`). Also note `21F0[2..3]` stays `0x0000` in motion and `21F1[2..3]` is the accelerator pedal (`213E`), not speed.
5. **No CAN engine diagnostics & no Mode `01`/`22` DPF PIDs:** `ATSP7` returns `CAN ERROR`, Mode `01` EGT/DPF PIDs return `7F 01 12`, and Mode `22` on K-Line returns `7F 22 11`.
6. **Physical KWP2000 and EOBD sessions are mutually exclusive:** once `ATSH8110F1` + `1081` is active, `0100` returns `7F 01 11`. Always close with `82` → `ATPC` before switching headers.

---

## Repository Contents

- **[`data/lids.json`](data/lids.json)** — Machine-readable schema of ECU metadata, all mapped single LIDs, composite blocks, EOBD notes, and DTC commands.
- **[`data/lids.csv`](data/lids.csv)** — Flat CSV table of mapped single LIDs and formulas.
- **[`data/positive-lids-inventory.csv`](data/positive-lids-inventory.csv)** — Complete anonymized inventory of all **179 positive Mode `21` LIDs** (`2100–21FF`) with payload byte lengths (helpful for anyone mapping the remaining unmapped LIDs).
- **[`docs/protocol-and-tuning.md`](docs/protocol-and-tuning.md)** — Complete ELM327/STN11xx init/teardown guide, Fast K-Line optimization (`STIP4 1` + hint `1` → `6.1–6.2 cmd/s`), and polling architecture.
- **[`docs/dtc-commands.md`](docs/dtc-commands.md)** — KWP2000 Mode `18` / `14` test matrix, byte decoding, and NRC reference.
- **[`docs/compatibility-and-pitfalls.md`](docs/compatibility-and-pitfalls.md)** — Verified compatibility matrix across protocols and third-party OBD apps (AlfaOBD, Torque Pro, Car Scanner, AlfaDPF).

---

## Contributions

- **Unmapped LIDs:** pull requests or issues with verified cross-checks against AlfaOBD / MultiECUScan (especially for remaining LIDs in [`data/positive-lids-inventory.csv`](data/positive-lids-inventory.csv) or differences on CF4 / 1.9 / 2.4 JTDm variants) are very welcome!

---

## Safety & Disclaimer

This repository provides **read-only diagnostic protocol documentation** (plus standard DTC clear `14FF00`) gathered experimentally on a **Bosch EDC16C39 CF5** (`SW 1037515032`).
- Always verify LIDs and formulas on your specific ECU hardware/software version — CF4 or other Bosch calibrations may use different offsets or scaling.
- Only execute **`14FF00` (Clear DTCs)** with **ignition ON and engine OFF (`0 RPM`)**.
- **Provided "as is", without warranty of any kind** (MIT License). Use at your own risk.
