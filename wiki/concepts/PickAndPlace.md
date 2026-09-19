---
title: "Pick-and-Place (Component Placement)"
type: concept
tags: [smt, pick-and-place, equipment, troubleshooting]
sources: [ipc-smt-pick-and-place-process-and-troubleshooting, the-benefits-of-an-all-in-one-solution-pick-and-place-jet-printer-and-glue-jetter-in-one-machine-for, solder-paste-jetting-and-jet-printing-solution-essemtec-ag]
last_updated: 2026-09-19
---

# Pick-and-Place (Component Placement)

## Definition
The second step of SMT assembly, following stencil printing and preceding reflow: automated machines pick components from their supply packaging and place them, correctly oriented, onto the solder-paste-covered lands of a PCB.

## Key Aspects
- **Component packaging**: tape and reel (most common, small passives), tubes/sticks (small-medium gullwing/J-lead parts), matrix trays/waffle packs (larger parts like QFPs/PLCCs).
- **Placement mechanisms**: high-speed rotating turrets with many nozzles for tape-and-reel parts; single/dual heads with interchangeable nozzles for larger components from tubes/trays.
- **Alignment**: a vision system reads PCB fiducial marks to verify board position/orientation, and images each component just before placement to verify it against the stored description (checking lead planarity/bending and placement accuracy).
- **Feeder advance/step**: a per-feeder calibration controlling how far tape indexes per pickup cycle — the most failure-prone manual setting; incorrect feeder loading (wrong part in wrong feeder location) is cited as the single biggest source of placement errors, even among experienced operators.
- **Common failure modes and fixes**: feeder not feeding (check tape threading, then advance setting), unreadable fiducials (board misoriented), tape jams, incorrect part/polarity in tube/tray feeders, gullwing lead coplanarity/skew, shifted components (correctable with tweezers), and systematic misplacement from worn machine parts, rail/nozzle misalignment, or poor board quality.
- **Preventive maintenance**: daily vacuuming of fallen components, trimming excess tape, wiping down dust (especially paper-tape dust), and periodic greasing/belt inspection.

- **All-in-one placement + jetting platforms** (added 2026-09-19): Essemtec's PUMA combines single/double/quadruple placement-axis modules, up to 280 feeders, solder-paste jetting and adhesive jetting on one machine driven by ePlace software, with Gerber import that simulates a stencil printer — aimed at NPI, high-mix and lot-size-1 work where high-speed lines suffer downtime and stencils are costly ([[the-benefits-of-an-all-in-one-solution-pick-and-place-jet-printer-and-glue-jetter-in-one-machine-for]], [[solder-paste-jetting-and-jet-printing-solution-essemtec-ag]]). See [[Essemtec]] and [[SolderPasteJetting]].

## Connections
- [[SolderPasteJetting]] — jetting integrated into placement platforms.
- [[StencilPrinting]] — precedes pick-and-place in the SMT assembly sequence (print → place → reflow).
- [[PostReflowDefects]] — placement-stage misalignment or lead-coplanarity issues can be a root cause of defects observed later, at reflow/AOI.

## Sources
- [[ipc-smt-pick-and-place-process-and-troubleshooting]] — operator-training walkthrough of component packaging, machine setup, placement operation, troubleshooting, and preventive maintenance.
- [[the-benefits-of-an-all-in-one-solution-pick-and-place-jet-printer-and-glue-jetter-in-one-machine-for]], [[solder-paste-jetting-and-jet-printing-solution-essemtec-ag]] — all-in-one placement + jetting platform (vendor material).
