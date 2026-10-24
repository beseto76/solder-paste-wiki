---
title: "How to Select Solder Paste Flux? (PCBCart)"
type: source
tags: [flux, rosin, no-clean, water-soluble, j-std-004, vendor-blog]
date: 2026-02-05
source_file: raw/how-to-select-solder-paste-flux-pcbcart.md
---

## Summary
A PCBCart blog post (last updated 5 Feb 2026) framing flux as the "chemical engine" of solder paste and comparing rosin, no-clean and water-soluble fluxes, with a short J-STD-004 decoding and process-related selection factors. Most of the raw file is site chrome.

## Key Claims
- **Flux functions**: deoxidation, wetting promotion (lower surface tension of molten solder), and atmospheric shielding during reflow. It must be active enough to clean surfaces but stable until the alloy reaches liquidus.
- **Rosin-based (R, RMA, RA)**: R = minimum activity for clean, solderable surfaces (e.g. gold pads); RMA = the military/medical/aerospace standard, fair cleaning power with safe non-conductive residue; RA = aggressive on oxidized surfaces but conductive residue that needs solvent removal.
- **No-clean**: small non-conductive residues for high-volume consumer work; residue may be tacky and can foul ATE test pins or compromise conformal coating, so high-reliability sectors often wash even no-clean boards.
- **Water-soluble (organic acid)**: very active even on stainless steel or tarnished copper; residue very conductive/corrosive, must be washed immediately with high-pressure DI water; gives the highest ionic cleanliness for high-frequency/high-voltage uses.
- **J-STD-004 code**: base RO/OR/RE/IN, activity L (<0.5% halides), M (0.5–2.0%), H (>2.0%), final digit 0 (halide-free) or 1 (contains halides). ROL0 is called the "gold standard" for high-reliability no-clean.
- **Selection factors**: thermal stability (SAC305 raised reflow to 240–250 °C; early burn-out causes poor wetting and "grapping" [sic]); flux is hygroscopic, so moisture can cause spattering and solder balls; adequate tack to avoid slump-driven bridging; conformal coating needs a residue-free surface, so a cleaning step may be advisable even with no-clean.

## Key Quotes
> "The chemical engine of the whole manufacturing process is in fact the flux in that paste." — introduction

## Connections
- [[FluxChemistry]] — RMA/RA rosin grades and process-driven selection.
- [[FluxClassification]] — code decoding.
- [[ReflowSoldering]] — reflow peak temperature and flux stability.
- [[PostReflowDefects]] — solder balling, bridging linked to flux moisture and slump.

## Contradictions
- Defines activity letters by halide percentage ("L <0.5% halides"), which conflates the activity letter with the halide band; [[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]] shows halide bands attach to the "1" designators only ("0" = 0.0% at every activity level).
- Calls ROL0 the "gold standard" whereas [[how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb]] lists REL0/ORL0 as the standard no-clean codes.
- "Grapping" (likely graping) again appears as an early-flux-burnout defect; see [[indium-corporations-new-type-6-jetting-solder-paste-hits-market]] for the term used in a product claim.
