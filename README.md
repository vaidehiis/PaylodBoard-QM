# PaylodBoard-QM
Altium design files for a 3U satellite Payload Board using the Raspberry Pi Compute Module 5, dual USB 3.0 camera ports, and dual Google Coral Accelerator Module units for onboard AI processing. Includes Ethernet, CSI, USB, e-fuses, and LDO-based power management.

**Altium Designer hardware design files for the Payload Board (Qualification Model).**

PaylodBoard-QM is a multi-compute satellite payload OBC (On-Board Computer) that integrates two Raspberry Pi compute modules (CM4 and CM5) and a Google Coral ML accelerator on a single board, alongside protected power distribution, Ethernet, USB, and camera interfaces. The board is designed as a **Qualification Model (QM)** — a representative hardware build used to validate the design ahead of flight-model fabrication.

---

## Key Features

- **Compute modules**
  - Raspberry Pi Compute Module 4 (CM4) — interfaces A / B / C
  - Raspberry Pi Compute Module 5 (CM5) — interfaces A / B / C
  - Google Coral accelerator (2 stages) for on-board ML inference
- **Power architecture**
  - eFuse-protected power input
  - eFuse-protected camera rails
  - Buck converters for primary rails
  - LDO regulators for low-noise rails
- **Connectivity**
  - Gigabit Ethernet
  - USB (CM5)
  - TM2S stacking connectors to the OBC backplane
- **Mechanical / outputs**
  - 3D STEP model (`Payload.step`)
  - Fabrication and assembly outputs via `PaylodBoard-QM.OutJob`
  - DXF mechanical drawing of the OBC stack-up

---

## Repository Contents

| Path | Purpose |
|------|---------|
| `PaylodBoard-QM.PrjPcb` | Altium Designer project file |
| `PaylodBoard-QM.OutJob` | Output job — fab, assembly, documentation |
| `Payload.PcbDoc` | Main PCB layout |
| `OBC-BB.PcbDoc` | OBC breakboard layout |
| `*.SchDoc` | Schematic sheets (compute, power, comms, etc.) |
| `Footprint-Lib-PhilsLab.PcbLib`, `TM2S.PcbLib` | Footprint libraries |
| `Schematic-Lib-PhilsLab.SchLib`, `TM2S.SchLib` | Schematic symbol libraries |
| `Payload.step` | 3D mechanical model |
| `PaylodBoard-QM.pdf` | Rendered schematic / documentation |
| `Project Outputs for PaylodBoard-QM/` | Generated Gerbers, BOM, drill files |
| `Project Logs for PaylodBoard-QM/` | ERC / DRC compile logs |
| `History/` | Altium local revision history |

---

## Tools

- **Altium Designer** — required to open the `.PrjPcb`, `.SchDoc`, and `.PcbDoc` files. Tested with recent stable releases.
- A PDF viewer is sufficient to review `PaylodBoard-QM.pdf` without Altium installed.
- A STEP-capable CAD viewer (FreeCAD, KiCad 3D viewer, Fusion 360, etc.) for `Payload.step`.

---

## Status

Hardware revision: **Qualification Model (QM)**. This repository tracks the design used for qualification testing — it is not the final flight build. Errata and design notes will be captured per revision as bring-up progresses.

---

## License

_To be selected by the project owner._ Common choices for hardware:
- **CERN-OHL-S** / **CERN-OHL-W** — open hardware licenses
- **MIT** / **Apache-2.0** — permissive
- **All rights reserved** — if the design is proprietary

Add a `LICENSE` file at the repository root once decided.

---

## Contributing

This is a hardware design repository. Pull requests are accepted for:
- Schematic / layout corrections backed by a clear reason (ERC, DRC, errata reference)
- Library symbol or footprint fixes
- Documentation improvements (README, fabrication notes, assembly notes)

Please open an issue first for any change that affects the bill of materials, power tree, or connector pinout.
