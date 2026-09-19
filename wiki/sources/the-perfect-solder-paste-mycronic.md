---
title: "Solder Paste Perfection at Jet Speed (Mycronic)"
type: source
tags: [jetting, spi, mycronic, closed-loop, vendor-news, 3d-inspection]
date: 2022-07-11
source_file: raw/the-perfect-solder-paste-mycronic.md
---

## Summary
A Mycronic news article (11 Jul 2022, title "Solder paste perfection at jet speed") on the MY700 jet printer and its integration with the PI-series 3D solder paste inspection (SPI) systems. About 60% of the raw file is a cookie-consent table, so the substantive content is about 1,500 words of vendor marketing. It adds the wiki's first description of **closed-loop SPI-to-printer repair** and of how jetted deposits differ from stencil-printed deposits for inspection.

## Key Claims
- **Positioning**: jet printing has matured with faster speeds, a wider paste range and tighter SPI integration; it removes stencil sourcing/cleaning/storage/redesign lead times and costs and can jet deposits **as fine as 210 µm**.
- **Paste ecosystem**: Senju, Koki, Tamura, AIM, Almit, Alpha, Henkel, Indium and others adapt pastes to the MY700 "standard ejector"; dozens of pastes are compatible, including low-temperature pastes and, most recently, a water-soluble paste.
- **SPI method**: the PI series uses 360° Moiré fringe projection with the **actual copper pad surface as the height reference (z = 0)** irrespective of solder-mask thickness or warpage, giving volume measurement with 0.1 µm height resolution; it inspects stencil- and jet-printed deposits with equal accuracy, including on 01005 pads or smaller.
- **Jetted vs. stencil deposits**: jetting produces flatter deposits than stencil printing for equal volume.
- **Expected-volume problem**: for stencil printing, expected volume derives from aperture Gerber data × stencil thickness; for jetting, reduction ratios are applied per pad and package, so the PI series imports the MY700's final program to compute expected volumes.
- **Paste-specific behaviour**: deposit shape varies with paste type (e.g. water-soluble vs. standard); the SPI handles water-soluble, leaded and lead-free pastes, even mixed on one board.
- **Closed-loop repair**: when SPI detects missing paste, it sends board ID plus location/volume to the MY700, which adds paste automatically. High-mix lines send repair information back to the jet printer; high-volume lines use the jet printer for add-ons and repair together, with a second SPI after jetting.
- IPC-A-610 Class 3 industries (medical, automotive, aerospace) need every deposit measured, tracked and traceable per serial number.

## Key Quotes
> "...the geometry of each solder paste deposit must also be recorded." — high-reliability traceability requirement

## Connections
- [[SolderPasteJetting]] — concept page (closed-loop repair section).
- [[SolderPasteInspection]] — pad-referenced 3D measurement and expected-volume calculation.
- [[Mycronic]] — company.
- [[StencilPrinting]] — hybrid stencil-plus-jet lines.
- [[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]] — 2014 paper on the older MY500 (350 µm minimum dot).

## Contradictions
- **Dot size vs. other sources**: 210 µm here vs. 350 µm for the MY500 in [[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]] (older machine) and "230 µm" for Mycronic in [[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]] (uncited). The 2022 vendor figure is the most direct.
- The wiki's existing [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]] finds an SPI measurement artifact on SMD vs. NSMD pads from height referencing; Mycronic claims its pad-referenced method avoids referencing error, an untested vendor claim.
- Vendor promotional article; no data tables.
