# IC Pinouts and Power Rail Reference

This document provides pin-by-pin reference tables, power rail conventions, decoupling rules, and verification requirements for the simulation models in `sim/models/` and hardware components used in Experiments 1 through 5. Always inspect physical package markings and official manufacturer datasheets before applying power.

## 1. LM324 (Quad Operational Amplifier - 14-Pin DIP/SOIC)
- Single-supply range: 3 V to 32 V (B-variant up to 36 V; confirm exact suffix).
- Common-mode input range includes the negative rail (GND in single-supply circuits).
- Decoupling: Place a 100 nF ceramic capacitor close to Pin 4 (VCC) and Pin 11 (GND).
- Verification flag: Verify against official datasheet before wiring.

| Pin | Signal | Function |
|---|---|---|
| 1 | OUT1 | Channel 1 Output |
| 2 | IN1- | Channel 1 Inverting Input |
| 3 | IN1+ | Channel 1 Non-Inverting Input |
| 4 | VCC | Positive Supply (V+) |
| 5 | IN2+ | Channel 2 Non-Inverting Input |
| 6 | IN2- | Channel 2 Inverting Input |
| 7 | OUT2 | Channel 2 Output |
| 8 | OUT3 | Channel 3 Output |
| 9 | IN3- | Channel 3 Inverting Input |
| 10 | IN3+ | Channel 3 Non-Inverting Input |
| 11 | GND | Negative Supply / Ground (V-) |
| 12 | IN4+ | Channel 4 Non-Inverting Input |
| 13 | IN4- | Channel 4 Inverting Input |
| 14 | OUT4 | Channel 4 Output |

## 2. LM339 (Quad Comparator - 14-Pin DIP/SOIC)
- Output stage: Open-collector. External pull-up resistors to the target logic rail are required on each active output.
- Single-supply range: ~2 V to 36 V (confirm exact suffix limits).
- Decoupling: Place a 100 nF ceramic capacitor close to Pin 3 (VCC) and Pin 12 (GND).
- Verification flag: Cross-check `sim/models/LM339.asy` and `sim/models/LM339.lib` against the official datasheet before wiring.

| Pin | Signal | Function |
|---|---|---|
| 3 | VCC | Positive Supply (V+) |
| 12 | GND | Negative Supply / Ground (V-) |
| Other pins | Comparators 1-4 | Verify exact per-channel IN+, IN-, and open-collector OUT pin mapping against datasheet and `sim/models/LM339.asy` before wiring |

## 3. MCP6001 (Single Operational Amplifier - LTspice Model Reference)
- Local simulation files: `sim/models/MCP6001.asy` and `sim/models/MCP6001.lib`.
- Treat as a simulation model reference; hardware build notes reference LM324.
- Decoupling: Place a 100 nF ceramic capacitor close to the supply pins if ever used in physical hardware.
- Verification flag: Verify against `sim/models/MCP6001.asy` and official datasheet before any physical substitution.

## 4. Logic ICs: SN74AHC00, CD4011BD, CD4069UB (14-Pin DIP/SOIC)
- Standard 14-pin logic rail convention: Pin 7 = GND (VSS), Pin 14 = VCC (VDD).
- Archive models include `SN74AHC00` (`sim/models/SN74AHC00.asy`, `sim/models/SN74AHC00.cir`) and `CD4069UB` (`sim/models/CD4069UB.asy`, `sim/models/CD4069UB.cir`). Hardware notes also reference `CD4011BD`.
- Decoupling: Place a 100 nF ceramic capacitor close to Pin 14 (VCC/VDD) and Pin 7 (GND/VSS).
- Unused input tie-off rule: Tie all unused logic inputs to a defined rail (GND or VCC/VDD) to prevent floating nodes and shoot-through current.
- Verification flag: Verify against local model and official datasheet before wiring.

| Pin | Standard 14-Pin Logic Convention | Notes |
|---|---|---|
| 7 | GND / VSS | Ground reference |
| 14 | VCC / VDD | Positive logic supply rail |
| 1-6, 8-13 | Gate inputs and outputs | Confirm exact gate pinout per part (`SN74AHC00`, `CD4011BD`, `CD4069UB`) against datasheet before wiring |

## 5. Discrete Output Stage: PN2222 (NPN) and BC557 (PNP)
- Confirm exact package markings and E-B-C pinout for both `PN2222` (NPN) and `BC557` (PNP) before assembly.
- Load: 8 ohm, 0.5 W speaker.
- Protection check: Verify non-overlapping drive signals (H1, H_1, H2, H_2) for dead-time and confirm appropriate series current limiting before power-up.

| Component | Type | Verification Check |
|---|---|---|
| PN2222 | NPN Transistor | Verify E-B-C pinout and current limits against datasheet |
| BC557 | PNP Transistor | Verify E-B-C pinout and current limits against datasheet |
| Speaker Load | 8 ohm, 0.5 W | Confirm dead-time and series current-limiting resistor before power-up |

## 6. Vendored Official Datasheets
- [LM324 (Texas Instruments)](../docs/datasheets/LM324_TI.pdf)
- [LM339 (Texas Instruments)](../docs/datasheets/LM339_TI.pdf)
- [SN74AHC00 (Texas Instruments)](../docs/datasheets/SN74AHC00_TI.pdf)
- [CD4069UB (Texas Instruments)](../docs/datasheets/CD4069UB_TI.pdf)
- [MCP6001 (Microchip)](../docs/datasheets/MCP6001_Microchip.pdf)
- `PN2222` and `BC557`: direct automated download returned HTML from onsemi; verify manually via official manufacturer datasheet.
