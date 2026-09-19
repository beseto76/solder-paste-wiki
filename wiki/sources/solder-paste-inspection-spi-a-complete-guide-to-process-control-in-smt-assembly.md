---
title: "Solder Paste Inspection (SPI): A Complete Guide to Process Control in SMT Assembly"
type: source
tags: [spi, quality-control, 3d-imaging, process-control]
date: 2025-11-27
source_file: raw/solder-paste-inspection-spi-a-complete-guide-to-process-control-in-smt-assembly.md
---

## Summary
A PCB-assembly vendor blog post (JLCPCB) introducing Solder Paste Inspection (SPI) as an automated 3D quality-control step between stencil printing and component placement. Describes SPI's operating principle (structured-light/laser triangulation), its five-step workflow, and a partial data-parameter/tolerance table. General/introductory in scope compared to the empirical SPI methodology already in the wiki; the source page is truncated mid-table in the raw scrape (only 2 of presumably several parameter rows captured).

## Key Claims
- **Why SPI matters**: cites research that over 60% of SMT assembly defects originate from solder paste printing (insufficient volume, bridging, misalignment); SPI is framed as the "first line of defense" catching deviations before placement/reflow, reducing rework and improving reliability.
- **How it works**: SPI systems use structured-light projection or laser-based scanning with triangulation to build a precise 3D height map of each paste deposit, capturing millions of data points per second, and compare it against CAD/Gerber target data.
- **Five-step workflow**: (1) stencil printing (paste volume depends on aperture size, stencil thickness, print speed, paste viscosity); (2) automatic PCB transport from printer to SPI machine, avoiding handling errors before paste dries/deforms; (3) 3D imaging/measurement; (4) data analysis vs. CAD/Gerber data; (5) results classification and operator feedback (insufficient volume, excessive paste, offset prints, bridging, shape deformation).
- **Data parameters (partial table, source truncated)**: Paste Height (vertical thickness) — tolerance ±20% of target; Paste Area (2D footprint on pad) — tolerance ±25%. The raw source cuts off here; additional parameters (e.g. volume, positional offset) that the article's structure implies are not captured in this ingestion.

## Key Quotes
> "Research indicates that over 60% of defects in SMT assembly originate from solder paste printing, including insufficient solder volume, bridging, or misaligned deposits, all of which can cause open circuits or shorts after reflow."

## Connections
- [[SolderPasteInspection]] — this source's introductory workflow description and tolerance figures (±20% height, ±25% area) complement the more technical measurement-artifact and CoPQ-based specification methodology already in the wiki from [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]].
- [[StencilPrinting]] — SPI's position immediately after stencil printing in the assembly sequence.
- [[PostReflowDefects]] — SPI's stated purpose of preventing the same defect types (bridging, insufficient solder) already covered there.

## Contradictions
- None found. The "60% of defects from printing" figure here is broadly consistent with the "~50-70%" estimate already cited in [[SolderPaste]] and [[StencilPrinting]] from [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]], and with Wikipedia's "50-90%" figure — treated as corroborating, not contradictory, given all are informal industry estimates rather than a single measured statistic.
- **Data limitation**: the source's parameter table is cut off mid-way in the raw scrape (ends after the Paste Area row); this page's SPI-parameter claims should not be treated as a complete tolerance specification.
