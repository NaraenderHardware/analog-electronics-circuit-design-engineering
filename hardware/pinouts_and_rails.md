# IC Pinouts and Power Rail Reference

This file documents rail specifications, decoupling rules, and verification requirements for the simulation models in `sim/models/` and hardware components used in Experiments 1 through 5. Always inspect physical package markings and official manufacturer datasheets before applying power.

## 1. LM324 (Quad Operational Amplifier)
- Package: 14-pin PDIP/SOIC (confirm exact suffix).
- Supply rails: Single-supply range 3 V to 32 V (B-variant up to 36 V; confirm exact suffix). Pin 4 = VCC (V+), Pin 11 = GND (V-).
- Common-mode input range includes the negative rail (GND in single-supply circuits).
- Channel mapping (standard 14-pin PDIP/SOIC):
  - Channel 1: Out = 1, In- = 2, In+ = 3
  - Channel 2: In+ = 5, In- = 6, Out = 7
  - Channel 3: Out = 8, In- = 9, In+ = 10
  - Channel 4: In+ = 12, In- = 13, Out = 14
- Decoupling: Place a 100 nF ceramic capacitor close to Pin 4 and Pin 11.
- Verification flag: Verify against local model/datasheet before wiring.

## 2. LM339 (Quad Comparator)
- Package: 14-pin PDIP/SOIC (confirm exact suffix).
- Supply rails: Single-supply range ~2 V to 36 V (confirm exact suffix limits). Pin 3 = VCC (V+), Pin 12 = GND (V-).
- Output stage: Open-collector. External pull-up resistors to the target logic rail are required on each active output.
- Decoupling: Place a 100 nF ceramic capacitor close to Pin 3 and Pin 12.
- Verification flag: Verify against local model/datasheet before wiring (`sim/models/LM339.asy`, `sim/models/LM339.lib`).

## 3. MCP6001 (Single Operational Amplifier - LTspice Model)
- Package: Simulation model reference (`sim/models/MCP6001.asy`, `sim/models/MCP6001.lib`). Confirm physical package if used in hardware.
- Supply rails: Verify exact datasheet supply limits before any physical test; hardware build notes reference LM324.
- Decoupling: Place a 100 nF ceramic capacitor close to the power supply pins.
- Verification flag: Verify against local model/datasheet before wiring (`sim/models/MCP6001.asy`, `sim/models/MCP6001.lib`).

## 4. SN74AHC00 (Quad 2-Input NAND Gate)
- Package: 14-pin logic IC (confirm exact package suffix).
- Supply rails: Standard 14-pin logic rail convention: Pin 7 = GND (VSS), Pin 14 = VCC (VDD). Tie all unused logic inputs to a defined rail (GND or VCC).
- Decoupling: Place a 100 nF ceramic capacitor close to Pin 14 and Pin 7.
- Verification flag: Verify against local model/datasheet before wiring (`sim/models/SN74AHC00.asy`, `sim/models/SN74AHC00.cir`).

## 5. CD4011BD (Quad 2-Input NAND Gate)
- Package: 14-pin CMOS logic IC (confirm exact package suffix).
- Supply rails: Standard 14-pin logic rail convention: Pin 7 = GND (VSS), Pin 14 = VDD (VCC). Tie all unused logic inputs to a defined rail (GND or VDD).
- Decoupling: Place a 100 nF ceramic capacitor close to Pin 14 and Pin 7.
- Verification flag: Verify against local model/datasheet before wiring (hardware note reference; no local SPICE model in `sim/models/`).

## 6. CD4069UB (Hex Inverter - LTspice Model)
- Package: 14-pin CMOS logic IC (simulation model in `sim/models/CD4069UB.asy`, `sim/models/CD4069UB.cir`).
- Supply rails: Standard 14-pin logic rail convention: Pin 7 = GND (VSS), Pin 14 = VDD (VCC). Tie all unused logic inputs to a defined rail (GND or VDD).
- Decoupling: Place a 100 nF ceramic capacitor close to Pin 14 and Pin 7.
- Verification flag: Verify against local model/datasheet before wiring (`sim/models/CD4069UB.asy`, `sim/models/CD4069UB.cir`).

## 7. Discrete Output Stage: PN2222 and BC557
- PN2222 (NPN) and BC557 (PNP): Confirm package type and exact E-B-C pinout before assembly.
- Supply rails: Confirm operating voltage and current limits against datasheet before power-up.
- Decoupling: Keep local 100 nF ceramic decoupling near the stage supply rails.
- Verification flag: Verify against local model/datasheet before wiring (PN2222 and BC557).
- Load: 8 ohm, 0.5 W speaker. Verify non-overlapping drive signals (H1, H_1, H2, H_2) and appropriate series current limiting before power-up.
