---
title: "Solder Paste (Sierra Circuits Knowledge Base)"
type: source
tags: [solder-paste, stencil-design, area-ratio, pin-in-paste, vendor-blog, j-std-005]
date: 2026-09-19
source_file: raw/solder-paste-sierra-circuits.md
---

## Summary
A PCB-fabricator knowledge-base article (Sierra Circuits / Proto Express, © 2026, undated) giving an introductory overview of solder paste classification, stencil design and pin-in-paste soldering. Several sections are headings only (the "Based on material" classification, and the advantages/disadvantages and step lists for pin-in-paste were stripped from the raw scrape), and about half of the file is navigation and contact boilerplate.

## Key Claims
- Solder paste = powdered solder + flux medium, applied through a stencil (usually stainless steel) whose apertures mirror the component pads.
- Classified three ways: **particle size** per IPC J-STD-005 (Types 1–8: 150–75, 75–45, 45–25, 38–20, 25–10, 15–5, 11–2, 8–2 µm), **flux type**, and material (section empty in the scrape).
- **Flux types**: rosin flux (low activity, moisture barrier, withstands high soldering temperature, for clean/easy surfaces); water-soluble (organic acids, thixotropic agents, solvents; activity from none to extremely high, so specifications should weigh corrosion and conductivity hazards); no-clean (rosin, solvent, a small portion of activator; low-to-moderate activity; no residue cleaning).
- **Stencil design**: too-thick stencils let surface tension hold paste on aperture walls. Aspect ratio = aperture width / stencil thickness; **area ratio = pad area (L×W) / aperture-wall area (2(L+W)×T)**. Apertures are usually slightly smaller than pads for a gasket seal; special apertures reduce paste on the inner edge of chip components to prevent **mid-chip solder balls**. Stainless steel is common, nickel for fine pitch; **step-up/step-down (multilevel) stencils** serve mixed fine-pitch and large parts; thermal pads use a "window" pattern to limit deposited solder.
- **Fiducials**: diameter 1–3 mm on both board and stencil, at least 3 mm from the board edge so conveyors/tools do not cover them.
- **Pin-in-paste (PIP)**: through-hole leads reflow-soldered like SMT parts, avoiding wave/hand-solder bridging.

## Key Quotes
> "Solder paste application is one of the most important aspects of surface mount assembly." — introduction

## Connections
- [[StencilPrinting]] — stencil thickness, aperture, step stencils, fiducials.
- [[SolderPowderParticleSize]] — Types 1–8 table (identical to Wikipedia's).
- [[FluxChemistry]] — three flux types.
- [[PostReflowDefects]] — mid-chip solder balling.

## Contradictions
- None. The Type table matches [[solder-paste-wikipedia]] exactly. It does not state the area-ratio release guideline (>0.66) recorded in [[SolderPowderParticleSize]]; that comes from [[e39-s05-03-timothy-o-neil-pdf]].
- Its "rosin flux… withstands high soldering temperatures" and "no-clean = rosin + activator" simplify the composition-based J-STD-004 classes; see [[FluxClassification]].
