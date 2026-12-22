# Experiment 3: H-Bridge Driver and Integration

## Objective
Generate non-overlapping complementary gate-drive signals (`H1`, `H_1`, `H2`, `H_2`) from `Vpwm+` and `Vpwm-` to prevent shoot-through in the discrete complementary BJT H-bridge driving the inductive speaker load.

## Components (`sim/FINAL.asc`)
- Logic: `U6, U8, U9, U11` (`SN74AHC00`), `U7, U10, U12..U17` (`CD4069UB`)
- Delay capacitors: `C5 = C6 = C7 = C8 = 820 pF`
- Output stage: `Q1, Q3` (`BC557B` PNP), `Q2, Q4` (`2N2222` NPN), `R11..R14 = 1 kOhm`
- Load model: `R15 = 16 Ohm`, `R16 = 16 Ohm`, `L1 = 10 mH` (`Rser = 1 mOhm`)

## Evidence
- Software captures: [EX3.1](../../captures/software/exp3/EX3.1.png) through [EX3.5](../../captures/software/exp3/EX3.5.png)
- Hardware captures: [EX3.1](../../captures/hardware/exp3/EX3.1.png) through [EX3.6](../../captures/hardware/exp3/EX3.6.png)
- Quantitative dead-time measurement: `NOT VERIFIED`.
