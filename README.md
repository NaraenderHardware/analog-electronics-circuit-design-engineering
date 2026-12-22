# analog-electronics-circuit-design-engineering

End-to-end analog electronics design, SPICE verification, and physical breadboard implementation across Experiments 1 through 5. This repository documents the progression from schematic modeling and intermediate stage verification to non-overlapping gate drive and a discrete transistor output stage driving an 8 ohm, 0.5 W speaker load.

## Quick Navigation
- [System Architecture and Full Schematic](#system-architecture-and-full-schematic)
- [Physical Hardware Implementation](#physical-hardware-implementation)
- [Experiment-by-Experiment Comparison (LTspice vs. Hardware)](#experiment-by-experiment-comparison-ltspice-vs-hardware)
- [Active Components, Pinouts, and Power Rails](#active-components-pinouts-and-power-rails)
- [Reproducibility and Simulation Notes](#reproducibility-and-simulation-notes)
- [Laboratory Manual (PDF)](docs/MANUAL.pdf)
- [Audio Demo](media/audio/AUDIO.m4a)
- [Bill of Materials (BOM)](hardware/bom.md)
- [Design Calculations](docs/design-calculations.md)
- [Calculation Audit](docs/calculation-audit.md)
- [Verification Notes](VERIFICATION_NOTES.md)

## System Architecture and Full Schematic

![Complete LTspice Schematic](captures/software/SCHEMATIC.png)

The design workflow progresses from the LTspice schematic (`sim/FINAL.asc`) and execution log (`sim/FINAL.log`) using local subcircuit and symbol models in `sim/models/` to staged breadboard validation captured via oscilloscope / ALM1000 screenshots.

Large binary waveform outputs (`sim/FINAL.raw` and `sim/FINAL.op.raw`) are excluded via `.gitignore` to keep repository history lightweight and stay within standard GitHub file-size limits.

## Physical Hardware Implementation

| Assembled Breadboard Prototype | Bench Wiring and Measurement Connections |
|---|---|
| ![Assembled breadboard prototype](hardware/photos/HARDWARE.jpg) | ![Bench wiring and measurement connections](hardware/photos/CONNECTION.jpg) |

See [hardware/bom.md](hardware/bom.md) for the bill of materials and [hardware/pinouts_and_rails.md](hardware/pinouts_and_rails.md) for pin-by-pin wiring and rail verification rules.

## Experiment-by-Experiment Comparison (LTspice vs. Hardware)

Each subsection pairs the existing LTspice simulation captures from `captures/software/expX/` with the corresponding physical bench captures from `captures/hardware/expX/`.

### Experiment 1
Objective: Stage 1 simulation and initial hardware waveform verification.

| LTspice Simulation | Hardware Capture 1 | Hardware Capture 2 |
|---|---|---|
| ![EXP1 Software](captures/software/exp1/EX1.png) | ![EXP1.1 Hardware](captures/hardware/exp1/EX1.1.png) | ![EXP1.2 Hardware](captures/hardware/exp1/EX1.2.png) |

### Experiment 2
Objective: Stage 2 simulation and hardware waveform verification across three capture points.

| Capture | LTspice Simulation | Hardware Capture |
|---|---|---|
| EX2.1 | ![EXP2.1 Software](captures/software/exp2/EX2.1.png) | ![EXP2.1 Hardware](captures/hardware/exp2/EX2.1.png) |
| EX2.2 | ![EXP2.2 Software](captures/software/exp2/EX2.2.png) | ![EXP2.2 Hardware](captures/hardware/exp2/EX2.2.png) |
| EX2.3 | ![EXP2.3 Software](captures/software/exp2/EX2.3.png) | ![EXP2.3 Hardware](captures/hardware/exp2/EX2.3.png) |

### Experiment 3 (Intermediate Gate Drive and Stage Verification)
Objective: Intermediate gate drive and stage verification comparing five LTspice captures with six hardware captures.

| Capture | LTspice Simulation | Hardware Capture |
|---|---|---|
| EX3.1 | ![EXP3.1 Software](captures/software/exp3/EX3.1.png) | ![EXP3.1 Hardware](captures/hardware/exp3/EX3.1.png) |
| EX3.2 | ![EXP3.2 Software](captures/software/exp3/EX3.2.png) | ![EXP3.2 Hardware](captures/hardware/exp3/EX3.2.png) |
| EX3.3 | ![EXP3.3 Software](captures/software/exp3/EX3.3.png) | ![EXP3.3 Hardware](captures/hardware/exp3/EX3.3.png) |
| EX3.4 | ![EXP3.4 Software](captures/software/exp3/EX3.4.png) | ![EXP3.4 Hardware](captures/hardware/exp3/EX3.4.png) |
| EX3.5 | ![EXP3.5 Software](captures/software/exp3/EX3.5.png) | ![EXP3.5 Hardware](captures/hardware/exp3/EX3.5.png) |
| EX3.6 | No software capture in archive | ![EXP3.6 Hardware](captures/hardware/exp3/EX3.6.png) |

### Experiment 4
Objective: Pre-output stage simulation and hardware verification.

| LTspice Capture 1 | LTspice Capture 2 | Hardware Capture |
|---|---|---|
| ![EXP4.1 Software](captures/software/exp4/EX4.1.png) | ![EXP4.2 Software](captures/software/exp4/EX4.2.png) | ![EXP4.1 Hardware](captures/hardware/exp4/EX4.1.png) |

### Experiment 5 (Final Output Stage)
Objective: Final discrete transistor output stage driving the 8 ohm, 0.5 W speaker load.

| LTspice Simulation | Hardware Capture 1 | Hardware Capture 2 | Final Output |
|---|---|---|---|
| ![EXP5 Software](captures/software/exp5/EX5.png) | ![EXP5.1 Hardware](captures/hardware/exp5/EX5.1.png) | ![EXP5.2 Hardware](captures/hardware/exp5/EX5.2.png) | ![Final Output Hardware](captures/hardware/exp5/FINAL_OUT.png) |

### Final Output and Audio Demo
- Laboratory manual: [docs/MANUAL.pdf](docs/MANUAL.pdf)
- Audio recording artifact: [media/audio/AUDIO.m4a](media/audio/AUDIO.m4a)

## Active Components, Pinouts, and Power Rails

Full pin-by-pin tables and verification notes are documented in [hardware/pinouts_and_rails.md](hardware/pinouts_and_rails.md).

| Part | Role | Supply / Rail Convention | Key Electrical Note |
|---|---|---|---|
| LM324 | Quad Op-Amp | Pin 4 = VCC (V+), Pin 11 = GND (V-) | 3 V to 32 V single supply (confirm suffix); 100 nF decoupling |
| LM339 | Quad Comparator | Pin 3 = VCC (V+), Pin 12 = GND (V-) | Open-collector outputs require external pull-up resistors; 100 nF decoupling |
| MCP6001 | Single Op-Amp (SPICE model) | Local model in `sim/models/` | Simulation model reference; hardware notes reference LM324 |
| SN74AHC00 | Quad 2-Input NAND Gate | Pin 7 = GND (VSS), Pin 14 = VCC (VDD) | Tie unused inputs to a defined rail; 100 nF decoupling |
| CD4011BD | Quad 2-Input NAND Gate | Pin 7 = GND (VSS), Pin 14 = VDD (VCC) | Hardware note reference; tie unused inputs; 100 nF decoupling |
| CD4069UB | Hex Inverter (SPICE model) | Pin 7 = GND (VSS), Pin 14 = VDD (VCC) | Simulation model in `sim/models/`; tie unused inputs |
| PN2222 | NPN Transistor | Discrete output stage | Verify exact E-B-C package pinout before power-up |
| BC557 | PNP Transistor | Discrete output stage | Verify exact E-B-C package pinout before power-up |

## Datasheets

Official manufacturer datasheet PDFs vendored under `docs/datasheets/`:
- [LM324 (Texas Instruments)](docs/datasheets/LM324_TI.pdf)
- [LM339 (Texas Instruments)](docs/datasheets/LM339_TI.pdf)
- [SN74AHC00 (Texas Instruments)](docs/datasheets/SN74AHC00_TI.pdf)
- [CD4069UB (Texas Instruments)](docs/datasheets/CD4069UB_TI.pdf)
- [MCP6001 (Microchip)](docs/datasheets/MCP6001_Microchip.pdf)

Unavailable via direct automated fetch (returned HTML instead of PDF; obtain manually from manufacturer site if needed): `PN2222`, `BC557`.

## Reproducibility and Simulation Notes

- Open `sim/FINAL.asc` in LTspice with the workspace `sim/models/` folder accessible so local symbols and subcircuits resolve (`CD4069UB.asy`/`.cir`, `LM339.asy`/`.lib`, `MCP6001.asy`/`.lib`, `SN74AHC00.asy`/`.cir`).
- Convergence directives used where applicable during transient simulation: `.options reltol=0.005 trtol=7 cshunt=1e-13`.
- Model-to-hardware differences (recorded in [VERIFICATION_NOTES.md](VERIFICATION_NOTES.md)): the archive includes `MCP6001` and `CD4069UB` SPICE models, while hardware notes reference `LM324` and `CD4011BD`. Confirm substitutions against datasheets before physical assembly.
- Missing plot configuration files: no LTspice `.plt` files were included in the archive.
- Binary outputs: `sim/FINAL.raw` and `sim/FINAL.op.raw` are ignored by `.gitignore`.

## Repository Structure and License

```text
analog-electronics-circuit-design-engineering/
|-- .gitignore
|-- LICENSE
|-- README.md
|-- VERIFICATION_NOTES.md
|-- docs/
|   `-- MANUAL.pdf
|-- media/
|   `-- audio/
|       `-- AUDIO.m4a
|-- sim/
|   |-- FINAL.asc
|   |-- FINAL.log
|   |-- FINAL.op.raw          (gitignored)
|   |-- FINAL.raw             (gitignored)
|   `-- models/
|       |-- CD4069UB.asy
|       |-- CD4069UB.cir
|       |-- LM339.asy
|       |-- LM339.lib
|       |-- MCP6001.asy
|       |-- MCP6001.lib
|       |-- SN74AHC00.asy
|       `-- SN74AHC00.cir
|-- hardware/
|   |-- bom.md
|   |-- pinouts_and_rails.md
|   `-- photos/
|       |-- CONNECTION.jpg
|       `-- HARDWARE.jpg
`-- captures/
    |-- software/
    |   |-- SCHEMATIC.png
    |   |-- exp1/ (EX1.png)
    |   |-- exp2/ (EX2.1.png - EX2.3.png)
    |   |-- exp3/ (EX3.1.png - EX3.5.png)
    |   |-- exp4/ (EX4.1.png - EX4.2.png)
    |   `-- exp5/ (EX5.png)
    `-- hardware/
        |-- exp1/ (EX1.1.png - EX1.2.png)
        |-- exp2/ (EX2.1.png - EX2.3.png)
        |-- exp3/ (EX3.1.png - EX3.6.png)
        |-- exp4/ (EX4.1.png)
        `-- exp5/ (EX5.1.png - EX5.2.png, FINAL_OUT.png)
```

This repository is licensed under the MIT License. See [LICENSE](LICENSE).
