---
title: "Surface Mount Component Placement (Pick-and-Place) Process and Troubleshooting (Operator Training)"
type: source
tags: [smt, pick-and-place, operator-training, equipment, troubleshooting]
date: unknown
source_file: raw/ipc-smt-pick-and-place-process-and-troubleshooting.md
---

## Summary
A procedural operator-training transcript (video/course script format, no author/date metadata) covering the second step of SMT assembly — pick-and-place component placement — after stencil printing and before reflow. It covers the three ways components are packaged (tape and reel, tubes/sticks, matrix trays/waffle packs), how placement machines pick up and place components (rotating turrets vs. single/dual heads), machine setup (board program/description, feeder loading and "feeder advance" calibration, conveyor rail and nozzle setup), the placement operation itself (vision-system fiducial alignment and per-component inspection), and a troubleshooting/preventive-maintenance section for common placement problems.

## Key Claims
- Assembly sequence context: (1) solder paste printed via stencil/squeegee, (2) components picked and placed onto paste-covered lands with leads aligned, (3) reflow oven heat activates flux and melts paste to form joints. Lead pitch has shrunk from ~2.5 mm (100 mil, through-hole) to as fine as ~0.38 mm (15 mil) for ultra-fine-pitch SMT, driving the accuracy demands on placement machines.
- **Component packaging**: tape and reel (most common; small components like chip R/C; 8/12/16 mm tape widths, loaded via a feeder jig with a specific "feeder advance/step" setting controlling how far the tape indexes per pickup — set incorrectly, the part isn't positioned for pickup); tubes/sticks (small-medium gullwing/J-lead parts, may stack on feeders or empty directly into them); matrix trays / waffle packs (larger parts like QFPs/PLCCs; trays can index automatically or be manually replenished).
- **Placement mechanisms**: high-speed rotating turret systems with many nozzles for tape-and-reel components ("machine gun" speed); single/dual placement heads with automatically-selected interchangeable nozzle sizes for larger devices from tubes/trays.
- **Machine setup**: verify board part/revision number matches documentation and program before starting; load/verify feeders in the exact documented locations (misloaded feeder = wrong part placed); some lines use barcode-reading "smart feeders" that verify correct component loading automatically; adjust conveyor rails for board width/thickness and set board supports; ensure correct nozzle sizes are staged.
- **Placement operation**: vision system reads fiducial marks to verify board alignment; an infrared beam triggers a camera to image each component immediately before placement, compared against the stored component description — checking for splayed/bent leads and correct placement location; first assembled board gets a full visual (and optionally automatic vision) inspection per a documented SOP before production ramps up.
- **Troubleshooting table** (machine problem → cause/fix): feeder not feeding → check tape threading first, then feeder-advance setting; component not picked up → wrong feeder location for that reel; fiducials unreadable/machine stops → board loaded in wrong orientation; tape jam → clear excess tape, re-verify threading; incorrect part/polarity → most common with tube/waffle/tray feeders, must be manually corrected; gullwing lead coplanarity or skew problems → sometimes caught by vision system before placement; shifted component → caught by vision or visual inspection, correctable with tweezers; systematically inaccurate placement across many components → poor/unreadable fiducials, or (on older machines) worn belts/parts causing "sloppy" placement (stopgap fix: programmed offset compensation), or misaligned rails/turret nozzles, faulty vision camera, or poor board quality.
- **Root-cause emphasis**: even with experienced operators, the single biggest source of placement errors is incorrect feeder loading — not machine malfunction.
- **Preventive maintenance (daily/end-of-shift)**: vacuum fallen components from inside the machine (prevents damage to moving parts); trim excess used tape from feeders (prevents jamming); wipe the machine with a lint-free cloth (paper-tape dust is a major contamination source); periodically grease table rods/bearings and inspect/replace worn belts.

## Key Quotes
> "even with experienced operators the biggest source of errors comes from loading the feeders incorrectly"

> "If several boards are assembled incorrectly, they will have to be scrapped or undergo costly rework operations. Both of which can affect the economic well-being of your company"

## Connections
- [[StencilPrinting]] — pick-and-place is the process step immediately after stencil printing in the SMT assembly sequence; this source frames the full print → place → reflow sequence explicitly.
- [[PostReflowDefects]] — placement-stage errors (misalignment, skewed/non-coplanar leads, shifted components) are upstream root causes that can manifest as post-reflow defects (e.g., tombstoning from asymmetric placement/solder wetting forces) even though this source doesn't make that link explicitly itself.

## Contradictions
- None identified against other ingested sources — this is the first source covering the pick-and-place process step specifically, filling a gap the wiki's `overview.md` had explicitly flagged as missing. Like [[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]], its filename references "troubleshooting," and here that content genuinely is present (see the troubleshooting table above) — unlike the printing-process source, which despite its filename lacked a defect-troubleshooting section.
