# Experiment 2: Single-Ended-to-Differential Input Converter and PWM Modulator

## Objective
Convert a single-ended AC-coupled audio signal into differential signals (`Vina+`, `Vina-`) centered at `V_CM = 2.5 V`, and compare them against the 5 kHz ramp (`VRAMP`) using dual open-collector comparators to produce complementary PWM signals (`Vpwm+`, `Vpwm-`).

## Components (`sim/FINAL.asc`)
- `U3`: MCP6001, `C2 = 2.2 uF`, `R5 = 10 kOhm`, `R6 = 10 kOhm`
- `U4, U5`: LM339, `R7 = R9 = 1 kOhm` (pull-ups)
- `R8 = R10 = 10 kOhm`, `C3 = C4 = 10 nF`

## Calculated Parameters
- High-pass coupling cutoff: `f_c = 1 / (2 * pi * 10e3 * 2.2e-6) = 7.23 Hz`
- Inverting gain: `A_v = -10k / 10k = -1.00 V/V`
- Output RC filter: `tau = 100 us`, `f_c = 1.59 kHz`

## Evidence
- Software captures: [EX2.1.png](../../captures/software/exp2/EX2.1.png), [EX2.2.png](../../captures/software/exp2/EX2.2.png), [EX2.3.png](../../captures/software/exp2/EX2.3.png)
- Hardware captures: [EX2.1.png](../../captures/hardware/exp2/EX2.1.png), [EX2.2.png](../../captures/hardware/exp2/EX2.2.png), [EX2.3.png](../../captures/hardware/exp2/EX2.3.png)
- Quantitative hardware readout: `NOT VERIFIED`.
