# Verification and Audit Notes

| Check Item | Status | Details |
|---|---|---|
| Archive flattening | Not needed (root used directly) | Source files were already at workspace root (no nested analog-electronics-circuit-design-engineering directory present). |
| File organization move | Completed | 44 source files moved into structured directories (`docs/`, `media/`, `sim/`, `hardware/`, `captures/`). |
| Generated documentation | Completed | 5 files created/maintained: `.gitignore`, `LICENSE`, `README.md`, `VERIFICATION_NOTES.md`, `hardware/bom.md`, `hardware/pinouts_and_rails.md`. |
| Legacy folders | Removed (0 remaining) | Empty legacy folders removed: `LTSPICE`, `SCREENSHOT\HARDWARE`, `SCREENSHOT\SOFTWARE`, `SCREENSHOT`. |
| sim/FINAL.raw (~33.3 MB) | Ignored by .gitignore | Exceeds standard GitHub single-file limits; excluded from Git tracking and kept locally. |
| sim/FINAL.op.raw | Ignored by .gitignore | Excluded with `*.op.raw` and `sim/FINAL.op.raw` rules. |
| Filename normalization | Renamed | `SCREENSHOT/HARDWARE/FINAL OUT.png` moved to `captures/hardware/exp5/FINAL_OUT.png`. |
| Model vs. hardware delta | Flagged | Archive contains `MCP6001` and `CD4069UB` SPICE models; lab notes reference `LM324` and `CD4011BD`. |
| Missing .plt files | Flagged | No LTspice `.plt` plot configuration files were included in the archive. |
| Pinout verification | Required before power-up | Confirm LM324, LM339, MCP6001, SN74AHC00, CD4011BD, CD4069UB, PN2222, and BC557 against datasheets. |
| Git initialization | Completed (local only) | Initialized local repository on branch `main` with one initial commit. No remote configured and no push performed. |

## Vendored Datasheet PDFs (`docs/datasheets/`)

| File | Size (bytes) | SHA-256 | Source URL |
|---|---|---|---|
| `LM324_TI.pdf` | 3960013 | `0BAB94EFE643EF3E09A32E4415FC8E4262611E82043DBD04DA077F9F3113B5C9` | https://www.ti.com/lit/ds/symlink/lm324.pdf |
| `LM339_TI.pdf` | 2159204 | `34BAD127017F9658B2287B36B2FB9BE8228B5A297CEBF96F449781A8F1A7C882` | https://www.ti.com/lit/ds/symlink/lm339-n.pdf |
| `SN74AHC00_TI.pdf` | 3493245 | `666FACA289B3C1757FA953F355550B377559D67A4D0E247D9E34A5238F7D5837` | https://www.ti.com/lit/ds/symlink/sn74ahc00.pdf |
| `CD4069UB_TI.pdf` | 1204063 | `F15EA92547B91F1C436B115BCA1BCFCD095AD7397E7E6BD1E5B65715373CCEF9` | https://www.ti.com/lit/ds/symlink/cd4069ub.pdf |
| `MCP6001_Microchip.pdf` | 931340 | `4F879AB31115ECFA149DFEA62073C9EFDBC4BECCBDFC3A8D7E10281F3877F8FB` | https://ww1.microchip.com/downloads/en/DeviceDoc/MCP6001-1R-1U-2-4-1-MHz-Low-Power-Op-Amp-DS20001733L.pdf |

Skipped / failed downloads (not saved):
- `PN2222_onsemi.pdf` (`https://www.onsemi.com/pdf/datasheet/pn2222-d.pdf`): returned HTML (`<!doc`, 308670 bytes).
- `BC557_onsemi.pdf` (`https://www.onsemi.com/pdf/datasheet/bc556-d.pdf`): returned HTML (`<!doc`, 308670 bytes).
