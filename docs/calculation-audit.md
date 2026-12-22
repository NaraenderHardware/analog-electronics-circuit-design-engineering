# Second-Pass Engineering Calculation Audit

Independent verification of every calculation in `docs/design-calculations.md` against `sim/FINAL.asc`, `docs/MANUAL.pdf`, and available manufacturer datasheets under `docs/datasheets/`. No measurements were invented; unavailable hardware readouts and unverified device parameters are marked `NOT VERIFIED`.

## Verification Summary Table

| Experiment | Calculation | Original Result | Independently Verified Result | Status | Explanation |
|---|---|---:|---:|---|---|
| Exp 1 | Ramp peak-to-peak amplitude `V_M = 2*(R2/R3)*V_CM` | 1.00 V | 1.0000 V | PASS | `2 * (10e3 / 50e3) * 2.5 = 1.0000 V`. Assumes symmetric rail-to-rail Schmitt output around `V_CM = 2.5 V`; actual `LM339` output with pull-up `R4 = 5.1 kOhm` is slightly below `VDD` and above `0 V` (`V_OL`). |
| Exp 1 | Oscillation frequency `F_SW = R3/(4*R2*R1*C1)` | 5.00 kHz | 5000.00 Hz (`T_SW = 200 us`) | PASS | `50e3 / (4 * 10e3 * 25e3 * 10e-9) = 5000.00 Hz`. Idealized formula ignores finite comparator propagation delay and `V_OL`. |
| Exp 1 | Pull-up sink current `I_sink = V_DD/R4` | 0.980 mA | 0.980 mA (0.000980 A) | PASS | `5 / 5100 = 0.00098039 A`. Ideal upper bound assuming `V_OL = 0 V`; actual current is slightly lower with nonzero `V_OL`. |
| Exp 1 | Pull-up dissipation `P_R4 = V_DD^2/R4` | 4.90 mW | 4.902 mW (0.004902 W) | PASS | `25 / 5100 = 0.00490196 W`. Worst-case continuous low; well below 0.25 W rating. |
| Exp 2 | AC coupling cutoff `f_c = 1/(2*pi*R5*C2)` | 7.23 Hz | 7.2343 Hz | PASS | `1 / (2 * pi * 10e3 * 2.2e-6) = 7.2343 Hz`. Dimensionally consistent. |
| Exp 2 | Inverting stage gain `A_v = -R6/R5` | -1.00 V/V | -1.0000 V/V | PASS | `-10e3 / 10e3 = -1.0000 V/V` around `V_CM = 2.5 V`. |
| Exp 2 | Pull-up sink current `I_sink = V_DD/R7` | 5.00 mA | 5.000 mA (0.005000 A) | PASS | `5 / 1000 = 0.005000 A`. Same ideal `V_OL = 0 V` upper bound assumption applies. |
| Exp 2 | Pull-up dissipation `P_R7 = V_DD^2/R7` | 25.0 mW | 25.000 mW (0.025000 W) | PASS | `25 / 1000 = 0.025000 W`. Well below 0.25 W rating. |
| Exp 2 | Output RC time constant `tau = R8*C3` | 100 us | 100.0 us (`1.0000E-4 s`) | PASS | `10e3 * 10e-9 = 1.0000E-4 s`. |
| Exp 2 | Output RC cutoff `f_c = 1/(2*pi*R8*C3)` | 1.59 kHz | 1591.55 Hz | PASS | `1 / (2 * pi * 100e-6) = 1591.55 Hz`. |
| Exp 3 | Estimated base drive `I_B = (V_drive - V_BE)/R_B` | 4.30 mA | 4.300 mA (0.004300 A) | PASS | `(5.0 - 0.7) / 1000 = 0.004300 A`. Idealized estimate; assumes full 5.0 V logic drive and `V_BE = 0.7 V`. |
| Exp 3 | Base resistor dissipation `P_RB = I_B^2 * R_B` | 18.5 mW | 18.490 mW (0.018490 W) | PASS | `(0.0043)^2 * 1000 = 0.018490 W`. Well below 0.25 W rating. |
| Exp 3 | Transistor collector current / forced beta / saturation | N/A | N/A | NOT VERIFIED | `PN2222` and `BC557` official datasheets were not downloaded (onsemi returned HTML); exact `V_CE(sat)` and load current waveform not verified. |
| Exp 4 | BPF1 MFB center frequency, Q, gain, BW | f0=156.43 Hz, Q=10.03, Ao=1.020 V/V, BW=15.60 Hz | f0=156.43 Hz, Q=10.03, Ao=1.020 V/V, BW=15.60 Hz | PASS | Mathematical check against `sim/FINAL.asc` (`R17=100k`, `R18=204k`, `R19=510`, `C9=C10=100n`) and `docs/MANUAL.pdf` page 10 targets (`f0=156.25 Hz`, `Q=10`, `Ao=1`). Physical filter measurements and live simulation re-execution remain `NOT VERIFIED`. |
| Exp 4 | BPF2 MFB center frequency, Q, gain, BW | f0=628.65 Hz, Q=10.02, Ao=1.000 V/V, BW=62.71 Hz | f0=628.65 Hz, Q=10.02, Ao=1.000 V/V, BW=62.71 Hz | PASS | Mathematical check against `sim/FINAL.asc` (`R20=54k`, `R21=108k`, `R22=270`, `C11=C12=47n`) and `docs/MANUAL.pdf` page 10 targets (`f0=625 Hz`, `Q=10`, `Ao=1`). Physical filter measurements and live simulation re-execution remain `NOT VERIFIED`. |
| Exp 5 | Summing weights `A_v1 = -R25/R23`, `A_v2 = -R25/R24` | -1.00 V/V | -1.0000 V/V | PASS | `-10e3 / 10e3 = -1.0000 V/V` per input channel around `V_CM = 2.5 V`. |
| All | Component tolerance worst-case bounds | N/A | N/A | NOT VERIFIED | Physical resistor/capacitor tolerances are not documented in the archive. |
| All | Hardware vs. theoretical numerical deviations | N/A | N/A | NOT VERIFIED | Quantitative oscilloscope/ALM1000 readings are not transcribed into repository text. |
| All | Logic-level compatibility (`SN74AHC00` vs `CD4069UB` / `CD4011BD`) | N/A | N/A | NOT VERIFIED | At 5 V supply, verify `V_IH`/`V_IL` thresholds from `SN74AHC00_TI.pdf` and `CD4069UB_TI.pdf` before mixed-family hardware wiring. |

## Notes and Recommendations
- No arithmetic errors were found in the verified calculations in `docs/design-calculations.md`.
- The key remaining engineering gaps are missing `PN2222`/`BC557` datasheets, unverified physical component tolerances, and un-transcribed hardware oscilloscope measurements.
