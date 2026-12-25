# KWP2000 DTC Commands (Mode `18` / `14`) — Bosch EDC16C39 CF5

On **Bosch EDC16C39 CF5** (K-Line, physical session `ATSH8110F1` + `1081`), the diagnostic trouble code (DTC) group code for **All DTCs** is **`FF00`** — **not `FFFF`**.

---

## 1. Live-Verified Command Matrix

All commands below were tested inside an active KWP2000 session (`1081` → `5081`) and cross-checked 1:1 against **AlfaOBD**:

| Raw Command | Timing | Raw ECU Response | Result / Meaning |
| :--- | :---: | :--- | :--- |
| **`1800FF00`** | `ATAT1` + `ATST64` | **`58 01 01 30 A4`** *(example with 1 DTC)* · **`58 00`** *(0 DTCs)* | **VALID — Read All DTCs** (matches AlfaOBD) |
| **`1800FF00`** | `ATAT2` + `ATST14` | **`58 01 01 30 A4`** | Also works under fast timing, though conservative timing is recommended |
| `1800FFFF` | `ATAT1` + `ATST64` | **`7F 18 12`** | **Rejected** (NRC `0x12`: *subFunctionNotSupported / invalidFormat*) |
| `1802FF00` | `ATAT1` + `ATST64` | **`7F 18 12`** | **Rejected** (NRC `0x12`) |
| `1802FFFF` | `ATAT1` + `ATST64` | **`7F 18 12`** | **Rejected** (NRC `0x12`) |
| `17FF00` | `ATAT1` + `ATST64` | **`7F 17 12`** | **Rejected** (Service `0x17` unsupported) |
| **`14FF00`** | `ATAT1` + `ATST64` | **`54 FF 00`** | **VALID — Clear All DTCs** *(ignition ON, engine OFF only!)* |
| `14FFFF` | `ATAT1` + `ATST64` | **`7F 14 12`** | **Rejected** (NRC `0x12`) |

> **Best practice:** Before sending `1800FF00` or `14FF00`, pause any live telemetry loop and temporarily restore conservative timing (`STIP4 5`, `ATAT1`, `ATST64`). Never treat a `7F ..` negative response or `NO DATA` as "0 DTCs".

---

## 2. Decoding `1800FF00` Responses

Response structure (spaces omitted when `ATS0` is active):

```text
58 <count:1B> [<dtc_hi:1B> <dtc_lo:1B> <status:1B>] × count
```

- When no faults are stored: **`58 00`** (`count = 0x00`).
- Each stored DTC occupies **3 bytes**: 2 bytes for the standard SAE J2012 code + 1 byte for the KWP2000 DTC status mask.

### Worked Example: `58 01 01 30 A4`

1. `58` — Positive response to Service `0x18` (`0x18 + 0x40`).
2. `01` — `1` DTC stored.
3. `01 30` — 2-byte DTC code:
   - First nibble = `0x0` (`0000b`):
     - Bits `3..2` (`00b`) → Prefix: `00`=`P`, `01`=`C`, `10`=`B`, `11`=`U` → **`P`**
     - Bits `1..0` (`00b`) → First digit: **`0`**
   - Remaining 3 hex nibbles → **`130`**
   - Decoded DTC: **`P0130`** (O2/Lambda Sensor Circuit)
4. `A4` (`1010 0100b`) — KWP2000 status byte:
   - Bit 7 (`0x80` = `1`): MIL / Warning Lamp requested ON.

### Minimal Reference Decoder (Python)

```python
def decode_kwp_dtcs(hex_resp: str) -> list[tuple[str, int]]:
    s = hex_resp.upper().replace(" ", "")
    if "7F18" in s:
        raise RuntimeError(f"ECU negative response: {s}")
    idx = s.index("58")
    payload = s[idx + 2:]
    count = int(payload[0:2], 16)
    prefixes = ("P", "C", "B", "U")
    out = []
    pos = 2
    for _ in range(count):
        if pos + 6 > len(payload):
            break
        code_hex = payload[pos:pos + 4]
        status = int(payload[pos + 4:pos + 6], 16)
        pos += 6
        if code_hex == "0000":
            continue
        first_nibble = int(code_hex[0], 16)
        dtc = f"{prefixes[(first_nibble >> 2) & 0x3]}{first_nibble & 0x3}{code_hex[1:]}"
        out.append((dtc, status))
    return out
```

---

## 3. Clearing DTCs (`14FF00`) — Safety Requirements

- **Only run with Ignition ON and Engine OFF (`0 RPM`).** Running clear commands with the engine running can be rejected with NRC `0x22` (*conditionsNotCorrect*) or cause undesirable ECU state resets.
- Expected positive confirmation: **`54FF00`** (followed by verifying `1800FF00` → **`5800`**).

---

## 4. Common KWP2000 Negative Response Codes (`7F <SID> <NRC>`)

| NRC (Hex) | ISO 14230 Meaning | Typical Cause on EDC16C39 |
| :---: | :--- | :--- |
| **`10`** | `generalReject` | Generic rejection |
| **`11`** | `serviceNotSupported` | E.g., sending Mode `22` on K-Line, or Mode `01` while inside physical `1081` session |
| **`12`** | `subFunctionNotSupported-invalidFormat` | Unsupported LID, or using `FFFF` instead of `FF00` on Mode `18`/`14` |
| **`22`** | `conditionsNotCorrect` | E.g., attempting to clear DTCs while engine is running |
| **`31`** | `requestOutOfRange` | Parameter outside allowed range |
| **`33`** | `securityAccessDenied` | Protected service requiring seed/key |
| **`78`** | `requestCorrectlyReceived-ResponsePending` | ECU needs more time; wait for final frame |
| **`7E` / `7F`** | `serviceNotSupportedInActiveSession` | Diagnostic session `1081` timed out — re-run `ATFI` + `1081` |
