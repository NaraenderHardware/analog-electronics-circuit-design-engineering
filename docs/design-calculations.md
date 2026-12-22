# Design Calculations (Derived from `sim/FINAL.asc` and `docs/MANUAL.pdf`)

All numerical values below are taken directly from `sim/FINAL.asc` and `docs/MANUAL.pdf`. Hardware measurements are marked `NOT VERIFIED` where no quantitative readout is recorded in text form inside the repository.

## Experiment 1: Ramp Generator

Source components (`sim/FINAL.asc`):
- `V2 = 5 V` (`VDD`)
- `V3 = 2.5 V` (`VCM`)
- `U1 = MCP6001` (manual lists `MCP6004` or equivalent)
- `U2 = LM339` (open-collector comparator)
- `R1 = 25 kOhm`, `R2 = 10 kOhm`, `R3 = 50 kOhm`, `R4 = 5.1 kOhm` (pull-up), `C1 = 10 nF`

### 1.1 Peak-to-Peak Ramp Amplitude (`V_M`)
- Equation (from `docs/MANUAL.pdf`, Eq. 1): `V_M = 2 * (R2 / R3) * V_CM`
- Substitution: `V_M = 2 * (10e3 / 50e3) * 2.5`
- Result: `V_M = 1.00 V` (matches manual target of 1 V peak-to-peak around `V_CM = 2.5 V`, i.e., 2.0 V to 3.0 V).

### 1.2 Oscillation Frequency (`F_SW`)
- Equation (from `docs/MANUAL.pdf`, Eq. 2): `F_SW = R3 / (4 * R2 * R1 * C1)`
- Substitution: `F_SW = 50e3 / (4 * 10e3 * 25e3 * 10e-9) = 50000 / 10`
- Result: `F_SW = 5000 Hz = 5.00 kHz` (period `T_SW = 200 us`, matching manual target).

### 1.3 LM339 Pull-Up Resistor (`R4 = 5.1 kOhm`)
- Sink current (low state, ideal `V_OL = 0 V`): `I_sink = V_DD / R4 = 5 / 5100 = 0.980 mA`
- Worst-case continuous dissipation: `P_R4 = V_DD^2 / R4 = 25 / 5100 = 4.90 mW` (well within a standard 0.25 W resistor rating).

## Experiment 2: Single-Ended-to-Differential Converter and PWM Modulator

Source components (`sim/FINAL.asc`):
- `U3 = MCP6001`, `C2 = 2.2 uF`, `R5 = 10 kOhm`, `R6 = 10 kOhm`
- `U4, U5 = LM339`, `R7 = R9 = 1 kOhm` (pull-ups)
- `R8 = R10 = 10 kOhm`, `C3 = C4 = 10 nF`

### 2.1 AC Coupling High-Pass Cutoff (`C2`, `R5`)
- Equation: `f_c = 1 / (2 * pi * R5 * C2)`
- Substitution: `f_c = 1 / (2 * pi * 10e3 * 2.2e-6)`
- Result: `f_c = 7.23 Hz` (passes audio frequencies well above 7.2 Hz while blocking DC offset).

### 2.2 Inverting Stage Voltage Gain (`R5`, `R6`)
- Equation: `A_v = -R6 / R5`
- Substitution: `A_v = -10e3 / 10e3`
- Result: `A_v = -1.00 V/V` (produces differential complement `Vina-` referenced to `V_CM = 2.5 V`).

### 2.3 Comparator Pull-Ups (`R7 = R9 = 1 kOhm`)
- Sink current (low state, ideal `V_OL = 0 V`): `I_sink = 5 / 1000 = 5.00 mA`
- Worst-case continuous dissipation: `P = 25 / 1000 = 25.0 mW` (well within a 0.25 W resistor rating).

### 2.4 Output RC Filter (`R8 = R10 = 10 kOhm`, `C3 = C4 = 10 nF`)
- Time constant: `tau = R * C = 10e3 * 10e-9 = 100 us`
- First-order cutoff: `f_c = 1 / (2 * pi * 100e-6) = 1.59 kHz`

## Experiment 3: H-Bridge Driver and Non-Overlapping Clock Generator

Source components (`sim/FINAL.asc`):
- Logic: `U6, U8, U9, U11 = SN74AHC00`; `U7, U10, U12..U17 = CD4069UB`
- Delay capacitors: `C5 = C6 = C7 = C8 = 820 pF`
- Output transistors: `Q1, Q3 = BC557B` (PNP), `Q2, Q4 = 2N2222` (NPN)
- Base resistors: `R11 = R12 = R13 = R14 = 1 kOhm`
- Load model: `R15 = 16 Ohm`, `R16 = 16 Ohm`, `L1 = 10 mH` (`Rser = 1 mOhm`)

### 3.1 Base Current Estimate (Idealized `V_BE = 0.7 V`, `V_drive = 5.0 V`)
- Equation: `I_B = (V_drive - V_BE) / R_B`
- Substitution: `I_B = (5.0 - 0.7) / 1000`
- Result: `I_B = 4.30 mA`
- Base resistor dissipation: `P_RB = I_B^2 * R_B = (4.30e-3)^2 * 1000 = 18.5 mW`.

## Experiment 4: Bandpass Filters (Multiple-Feedback Topology)

Source components (`sim/FINAL.asc`) and specifications (`docs/MANUAL.pdf`, page 10):
- Targets: `V_DD = 5 V`, `V_CM = 2.5 V`, `A_o1 = A_o2 = 1 (0 dB)`, `Q_o1 = Q_o2 = 10`, `f_o1 = 156.25 Hz`, `f_o2 = 625 Hz`.
- Equations (equal-C MFB bandpass, `C1 = C2 = C`):
  - `w_0 = (1 / C) * sqrt((R1 + R3) / (R1 * R2 * R3))`, `f_0 = w_0 / (2 * pi)`
  - `Q = pi * f_0 * R2 * C`
  - `A_o = R2 / (2 * R1)`
  - `BW = f_0 / Q`, `f_L = f_0 * (sqrt(1 + 1/(4*Q^2)) - 1/(2*Q))`, `f_H = f_0 * (sqrt(1 + 1/(4*Q^2)) + 1/(2*Q))`

Filter 1 (`U18 = MCP6001`, `R17 = 100 kOhm`, `R18 = 204 kOhm`, `R19 = 510 Ohm`, `C9 = C10 = 100 nF`):
- `f_0 = 156.43 Hz` (target: 156.25 Hz)
- `Q = 10.03` (target: 10)
- `A_o = 1.020 V/V` (target: 1.00)
- `BW = 15.60 Hz` (`f_L = 148.82 Hz`, `f_H = 164.43 Hz`)

Filter 2 (`U19 = MCP6001`, `R20 = 54 kOhm`, `R21 = 108 kOhm`, `R22 = 270 Ohm`, `C11 = C12 = 47 nF`):
- `f_0 = 628.65 Hz` (target: 625 Hz)
- `Q = 10.02` (target: 10)
- `A_o = 1.000 V/V` (target: 1.00)
- `BW = 62.71 Hz` (`f_L = 598.08 Hz`, `f_H = 660.79 Hz`)

## Experiment 5: Summing Amplifier (Adder)

Source components (`sim/FINAL.asc`):
- `U20 = MCP6001`, `R23 = 10 kOhm`, `R24 = 10 kOhm`, `R25 = 10 kOhm`
- Input test source: `V1 = SINE(2.5 0.41 625)` (DC offset 2.5 V, peak amplitude 0.41 V, frequency 625 Hz)
- Channel gains (inverting around `V_CM = 2.5 V`):
  - `A_v1 = -R25 / R23 = -10e3 / 10e3 = -1.00 V/V`
  - `A_v2 = -R25 / R24 = -10e3 / 10e3 = -1.00 V/V`
- Hardware quantitative comparison: `NOT VERIFIED` (visual screenshots exist under `captures/hardware/exp5/`).
