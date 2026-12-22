# Verification and Audit Notes

| Check | Status | Evidence | Notes |
|---|---|---|---|
| Repository file organization | PASS | `docs/`, `media/`, `sim/`, `hardware/`, `captures/` | 44 source files moved; zero empty legacy folders remaining. |
| LTspice schematic and log inspection | PASS | `sim/FINAL.asc`, `sim/FINAL.log` | LTspice 26.2.1; `reltol=0.005 trtol=7 cshunt=1e-13`; Direct Newton OP succeeded in 15.211 s. |
| Large binary exclusion | PASS | `.gitignore`, `git ls-files` | `sim/FINAL.raw` and `sim/FINAL.op.raw` remain untracked and excluded. |
| Official datasheet PDFs (6 of 8) | PASS | `docs/datasheets/README.md` | `LM324_TI.pdf`, `LM339_TI.pdf`, `SN74AHC00_TI.pdf`, `CD4069UB_TI.pdf`, `MCP6001_Microchip.pdf`, `CD4011B_TI.pdf` verified (`%PDF-` header + SHA-256). |
| PN2222 / BC557 datasheets | NOT VERIFIED | `docs/datasheets/README.md` | `CD4011B / CD4011BD` datasheet coverage is now available (`CD4011B_TI.pdf`). `PN2222` and `BC557` remain unresolved (onsemi returned HTML; Nexperia returned HTTP 403). |
| Circuit calculations from `sim/FINAL.asc` | PASS | `docs/design-calculations.md` | Exp 1 (`V_M = 1.00 V`, `F_SW = 5.00 kHz`), Exp 2 (`f_c = 7.23 Hz`, `A_v = -1.00`), Exp 3 (`I_B = 4.30 mA`), Exp 5 (`A_v1 = A_v2 = -1.00`). |
| Experiment-by-experiment reports | PASS | `docs/experiments/experiment-1.md` .. `experiment-5.md` | Derived from `docs/MANUAL.pdf` and `sim/FINAL.asc`. |
| Embedded image link verification | PASS | `README.md` | 30 relative image links verified on disk (0 broken). |
| Quantitative hardware oscilloscope readouts | NOT VERIFIED | `captures/hardware/` | Screenshot-only evidence; numerical readings not transcribed into repository text. |
| LTspice live re-execution | NOT VERIFIED | Environment check | Static schematic/log review performed; LTspice CLI not invoked in this session. |
| Model vs. hardware delta | PASS (documented) | `sim/models/`, `hardware/pinouts_and_rails.md` | Archive uses `MCP6001` and `CD4069UB` SPICE models; hardware notes reference `LM324` and `CD4011BD`. |
| Zero-emoji policy | PASS | New/updated Markdown files | No emojis present. |
