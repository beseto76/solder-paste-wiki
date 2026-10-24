---
title: "The Solder Paste Printing Process: Critical Parameters, Defect Scenarios, Specifications, and Cost Reduction"
type: source
tags: [smt, stencil-printing, spi, post-reflow-defects, cost-of-poor-quality]
date: 2011-01-01
source_file: raw/43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-.md
---

## Summary
Huang, Lin, Ying (National Taipei University of Technology) and Ku (Wistron Corporation) — published in *Soldering & Surface Mount Technology* 23(4), 2011 — analyze production data (~23,000 PCBs, 37 models) from a Taiwan-based EMS company to identify which stencil-printing process parameters most affect solder paste deposition, and how solder paste inspection (SPI) measurements correlate with post-reflow defects (tombstoning, solder opens, solder shorts). They propose statistically grounded SPI specifications, including a cost-of-poor-quality (CoPQ) minimization method using a Weibull-distribution model.

## Key Claims
- Industry reports cited: ~50-70% of soldering defects are attributable to the solder paste printing process.
- **Printing pressure**: higher pressure → lower solder deposition (paste is "scooped away" at excessive pressure).
- **Front vs. rear squeegee**: significant difference in deposition between the two, traced in this study to a misaligned pressure-application rod on the rear squeegee fixture — a machine-specific mechanical issue, not a universal printing law.
- **Distance to initial printing location**: insufficient travel distance before the aperture leaves irregular, non-rolled paste and higher deposition variation (CV) at that region.
- **Board-edge effect**: regions near the board edge get significantly more deposition due to a gap between stencil and board caused by the conveyor fixture.
- **First-board effect**: first two boards printed from a freshly supplied paste roll show significantly lower deposition due to air blisters — the paper recommends printing ≥2 test boards before mass production.
- **Stencil aperture orientation**: apertures parallel to print direction (0°) give significantly higher transfer ratio than 45° vector print — the sharp corner at 45° impedes paste release.
- **Aspect ratio / area ratio**: higher aspect ratio and area ratio stencils give greater, less variable transfer ratio (consistent with IPC-7525 guidance of aspect ratio > 1.5, area ratio > 0.66).
- **Solder mask + legend ink thickness**: measured average 0.038 mm (SD 0.0032 mm) across 20 PCBs, exceeding the 0.035 mm spec — recommends nominal solder thickness target = stencil thickness + 0.038 mm.
- **SMD vs. NSMD pads**: SPI measures ~0.01 mm less solder thickness on solder-mask-defined (SMD) pads than non-SMD (NSMD) pads, due to an SPI reference-scan algorithm artifact (mask height mistaken for pad height) — SPI specs for SMD pads need an offset correction.
- **Defect correlation**: tombstoning and solder opens were largely *not* explained by low solder volume in this dataset (opens attributed instead to poor solderability/lead coplanarity); solder shorts *were* correlated with excessive solder volume/area and accounted for 70% of all defects observed.
- **CoPQ-based SPI spec**: using a Weibull model of solder-volume distributions with/without shorts (shape/scale params fit per class), the paper derives a recommended upper spec limit (USL) of 0.043 mm³ for a 0.4-mm pitch TSOP, minimizing total cost (assumed $1 false-alarm cost, $2 escape cost) at ~$0.93.

## Key Quotes
> "the higher the printing pressure, the more solder paste is scooped away, leading to lower solder deposition" — Conclusions

> "Shorts were found to indeed relate to excessive solder deposition. In this study, shorts accounted for 70 per cent of all defects." — Conclusions

## Connections
- [[SolderPaste]] — conventional Sn-Ag-Cu SMT paste, the mainstream case this wiki's [[1-s2-0-s2238785425015303-main-pdf]] source is a specialized (low-temp nanoparticle) variant of.
- [[StencilPrinting]] — this paper's core subject: process/stencil/PCB design parameters governing paste transfer.
- [[SolderPasteInspection]] — SPI measurement methodology, specification-setting, and known measurement artifacts (SMD/NSMD offset).
- [[PostReflowDefects]] — tombstoning, solder opens, solder shorts, and their correlation (or lack thereof) with SPI-measured deposition.

## Contradictions
- None found against other ingested sources. Note for future ingests: this paper's finding that tombstoning/opens were *not* well explained by solder-volume deficiency is dataset-specific (one EMS company's production line) — flag if a later source (e.g. IPC defect-troubleshooting docs) asserts a more general/direct volume→tombstone causal link, since that would need reconciling with this paper's empirical finding.
