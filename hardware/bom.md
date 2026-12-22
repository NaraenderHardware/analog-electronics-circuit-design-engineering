# Bill of Materials (BOM)

## LTspice Models in `sim/models/`
| Part | Function | Local Model Files |
|---|---|---|
| CD4069UB | Hex Inverter | `sim/models/CD4069UB.asy`, `sim/models/CD4069UB.cir` |
| LM339 | Quad Comparator (Open-Collector) | `sim/models/LM339.asy`, `sim/models/LM339.lib` |
| MCP6001 | Single Op-Amp | `sim/models/MCP6001.asy`, `sim/models/MCP6001.lib` |
| SN74AHC00 | Quad 2-Input NAND Gate | `sim/models/SN74AHC00.asy`, `sim/models/SN74AHC00.cir` |

## Hardware Active Components (Reference)
| Part | Function | Notes |
|---|---|---|
| LM324 | Quad Op-Amp | 14-pin DIP/SOIC; verify silkscreen and datasheet before wiring |
| LM339 | Quad Comparator | Open-collector; requires pull-up resistors; cross-check `sim/models/LM339.asy` and `sim/models/LM339.lib` |
| SN74AHC00 / CD4011BD | Quad 2-Input NAND | 5 V rail target; tie unused inputs; cross-check `sim/models/SN74AHC00.asy` and `sim/models/SN74AHC00.cir` |
| PN2222 | NPN Transistor | Discrete output stage; verify E-B-C |
| BC557 | PNP Transistor | Discrete output stage; verify E-B-C |

## Passives and Load
- Decoupling capacitors (100 nF ceramic at IC supply rails)
- Filter capacitors (e.g., 100 nF stage capacitors)
- Pull-up resistors for LM339 open-collector outputs
- Series current-limiting resistor for load protection
- Speaker load: 8 ohm, 0.5 W
