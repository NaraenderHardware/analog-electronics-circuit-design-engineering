# Experiment 1: Ramp Generator

## Objective
Generate a 5 kHz, 1 V peak-to-peak ramp/triangle waveform (`VRAMP`) centered around `V_CM = 2.5 V` using an op-amp RC integrator and a Schmitt trigger (`docs/MANUAL.pdf`, page 3).

## Components (`sim/FINAL.asc`)
- `U1`: MCP6001 (manual lists MCP6004 or equivalent)
- `U2`: LM339 (open-collector comparator)
- `R1 = 25 kOhm`, `R2 = 10 kOhm`, `R3 = 50 kOhm`, `R4 = 5.1 kOhm`, `C1 = 10 nF`
- Supplies: `V2 = 5 V` (`VDD`), `V3 = 2.5 V` (`VCM`)

## Calculated Parameters
- `V_M = 2 * (R2 / R3) * V_CM = 1.00 V` peak-to-peak
- `F_SW = R3 / (4 * R2 * R1 * C1) = 5.00 kHz` (`T_SW = 200 us`)
- `R4` pull-up sink current (ideal `V_OL = 0 V`): `0.980 mA`

## Evidence
- Software capture: [captures/software/exp1/EX1.png](../../captures/software/exp1/EX1.png)
- Hardware captures: [captures/hardware/exp1/EX1.1.png](../../captures/hardware/exp1/EX1.1.png), [captures/hardware/exp1/EX1.2.png](../../captures/hardware/exp1/EX1.2.png)
- Quantitative hardware readout: `NOT VERIFIED` (screenshot-only evidence in archive).
