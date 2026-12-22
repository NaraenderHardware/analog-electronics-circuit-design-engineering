# Experiment 5: Adder (Summing Amplifier) and Final Output

## Objective
Sum the outputs of the dual bandpass filters (`Vout_bpf1`, `Vout_bpf2`) around `V_CM = 2.5 V` using an inverting summing amplifier (`Vout_adder`) to drive the Class-D audio amplifier and speaker load.

## Components (`sim/FINAL.asc`)
- `U20`: MCP6001
- `R23 = R24 = R25 = 10 kOhm` (unity inverting weights `-1.00 V/V` per channel)
- Test input source: `V1 = SINE(2.5 0.41 625)`

## Evidence
- Software capture: [EX5.png](../../captures/software/exp5/EX5.png)
- Hardware captures: [EX5.1.png](../../captures/hardware/exp5/EX5.1.png), [EX5.2.png](../../captures/hardware/exp5/EX5.2.png), [FINAL_OUT.png](../../captures/hardware/exp5/FINAL_OUT.png)
- Audio recording: [media/audio/AUDIO.m4a](../../media/audio/AUDIO.m4a)
- Quantitative hardware readout: `NOT VERIFIED`.
