# Experiment 4: Bandpass Filter

## Objective
Implement dual active bandpass filters (`Vout_bpf1`, `Vout_bpf2`) to condition the incoming audio signal (`Vin_audio`) before summing.

## Components (`sim/FINAL.asc`)
- BPF1 (`U18 = MCP6001`): `R17 = 100 kOhm`, `R18 = 204 kOhm`, `R19 = 510 Ohm`, `C9 = C10 = 100 nF`
- BPF2 (`U19 = MCP6001`): `R20 = 54 kOhm`, `R21 = 108 kOhm`, `R22 = 270 Ohm`, `C11 = C12 = 47 nF`

## Calculated MFB Bandpass Parameters (`docs/MANUAL.pdf`, page 10 targets)
- BPF1: `f_0 = 156.43 Hz` (target 156.25 Hz), `Q = 10.03` (target 10), `A_o = 1.020 V/V`, `BW = 15.60 Hz` (`148.82 Hz` to `164.43 Hz`)
- BPF2: `f_0 = 628.65 Hz` (target 625 Hz), `Q = 10.02` (target 10), `A_o = 1.000 V/V`, `BW = 62.71 Hz` (`598.08 Hz` to `660.79 Hz`)

## Evidence
- Software captures: [EX4.1.png](../../captures/software/exp4/EX4.1.png), [EX4.2.png](../../captures/software/exp4/EX4.2.png)
- Hardware capture: [EX4.1.png](../../captures/hardware/exp4/EX4.1.png)
- Quantitative passband measurement: `NOT VERIFIED`.
