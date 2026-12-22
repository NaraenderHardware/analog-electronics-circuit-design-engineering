# analog-electronics-circuit-design-engineering

Engineering files, LTspice schematics and models, breadboard hardware photographs, and software/hardware verification captures for Analog Electronics Experiments 1 through 5.

## Engineering Summary
This repository consolidates the laboratory manual, SPICE simulation assets, hardware documentation, and side-by-side waveform captures for Experiments 1 through 5:
- Laboratory manual and reference audio documentation
- LTspice schematic, execution log, and local subcircuit/symbol models
- Breadboard hardware build photographs and oscilloscope / ALM1000 captures
- Experiment-by-experiment software (LTspice) and hardware verification records

## Directory Tree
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
    |   |-- exp1/
    |   |   `-- EX1.png
    |   |-- exp2/
    |   |   |-- EX2.1.png
    |   |   |-- EX2.2.png
    |   |   `-- EX2.3.png
    |   |-- exp3/
    |   |   |-- EX3.1.png
    |   |   |-- EX3.2.png
    |   |   |-- EX3.3.png
    |   |   |-- EX3.4.png
    |   |   `-- EX3.5.png
    |   |-- exp4/
    |   |   |-- EX4.1.png
    |   |   `-- EX4.2.png
    |   `-- exp5/
    |       `-- EX5.png
    `-- hardware/
        |-- exp1/
        |   |-- EX1.1.png
        |   `-- EX1.2.png
        |-- exp2/
        |   |-- EX2.1.png
        |   |-- EX2.2.png
        |   `-- EX2.3.png
        |-- exp3/
        |   |-- EX3.1.png
        |   |-- EX3.2.png
        |   |-- EX3.3.png
        |   |-- EX3.4.png
        |   |-- EX3.5.png
        |   `-- EX3.6.png
        |-- exp4/
        |   `-- EX4.1.png
        `-- exp5/
            |-- EX5.1.png
            |-- EX5.2.png
            `-- FINAL_OUT.png
```

## Component and SPICE Model Summary
See [hardware/bom.md](hardware/bom.md) and [hardware/pinouts_and_rails.md](hardware/pinouts_and_rails.md) for full details and rail verification rules.

| Part | Role | Local LTspice Files | Hardware Reference |
|---|---|---|---|
| LM324 | Quad Op-Amp | None (use MCP6001 model reference) | 14-pin DIP/SOIC |
| LM339 | Quad Comparator (open-collector) | `sim/models/LM339.asy`, `sim/models/LM339.lib` | 14-pin DIP/SOIC; pull-ups required |
| MCP6001 | Single Op-Amp | `sim/models/MCP6001.asy`, `sim/models/MCP6001.lib` | Simulation model reference |
| SN74AHC00 | Quad 2-Input NAND Gate | `sim/models/SN74AHC00.asy`, `sim/models/SN74AHC00.cir` | 14-pin logic IC |
| CD4011BD | Quad 2-Input NAND Gate | None (hardware note reference) | 14-pin CMOS logic IC |
| CD4069UB | Hex Inverter | `sim/models/CD4069UB.asy`, `sim/models/CD4069UB.cir` | Simulation model reference |
| PN2222 | NPN Transistor | Built-in / discrete | Output stage; verify E-B-C |
| BC557 | PNP Transistor | Built-in / discrete | Output stage; verify E-B-C |

## Capture and Artifact Index
- Manual: [docs/MANUAL.pdf](docs/MANUAL.pdf)
- Audio: [media/audio/AUDIO.m4a](media/audio/AUDIO.m4a)
- Hardware setup photos: [hardware/photos/](hardware/photos/) (`CONNECTION.jpg`, `HARDWARE.jpg`)
- Software (LTspice) captures: [captures/software/](captures/software/) (`SCHEMATIC.png`, `exp1/` through `exp5/`)
- Hardware captures: [captures/hardware/](captures/hardware/) (`exp1/` through `exp5/`, including `FINAL_OUT.png`)
- Audit log: [VERIFICATION_NOTES.md](VERIFICATION_NOTES.md)

## Reproducibility and Safety Notes
- LTspice convergence directives: where applicable during transient runs, use `.options reltol=0.005 trtol=7 cshunt=1e-13`.
- Datasheet pinout verification: always confirm physical package markings and official manufacturer datasheets before applying power to LM324, LM339, MCP6001, SN74AHC00, CD4011BD, CD4069UB, PN2222, and BC557.
- Binary exclusions: `sim/FINAL.raw` and `sim/FINAL.op.raw` are excluded via `.gitignore` and kept local only.
- Remote status: Local Git repository initialized with no remote configured; remote push is pending manual setup.
