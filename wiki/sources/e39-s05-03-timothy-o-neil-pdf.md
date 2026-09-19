---
title: "The Impact of Reduced Solder Alloy Powder Size on Solder Paste Print Performance"
type: source
tags: [smt, stencil-printing, solder-powder, spi, area-ratio, sac305]
date: 2016-01-01
source_file: raw/e39-s05-03-timothy-o-neil-pdf.md
---

## Summary
O'Neill, Tafoya, and Ramirez (AIM) present a controlled DOE study comparing Type 4, 5, and 6 SAC305 solder pastes (IPC J-STD-005 particle-size classes) on print transfer efficiency (TE), volume consistency (CV), and slump/bridging, across fresh vs. room-temperature-aged paste, four pause times (0/30/60/90 min), and multiple pad/aperture geometries on a dedicated Solder Paste Evaluation Board test vehicle. It follows up a 2011 T3-vs-T4 study, extending the question of whether finer mesh powder meaningfully improves fine-pitch printability as apertures shrink toward and below the industry's 0.66 area-ratio guideline.

## Key Claims
- IPC J-STD-005 defines solder powder Types 1-8 by particle size (e.g., Type 4: 20-38 µm, Type 5 and Type 6 progressively finer) — smaller types enable finer-pitch printing but increase susceptibility to surface oxidation, affecting shelf life and reflow behavior.
- **"5-Ball Rule"**: the smallest printable aperture for a given powder type is ~5× the largest particle diameter in that powder (e.g., ~4.5 mil min. aperture for T5, ~2 mil for T6).
- **Area ratio (AR)** = aperture area / aperture wall area; industry guideline is AR > 0.66 for reliable paste release with T3 paste — this study tests whether that threshold shifts with finer powders.
- At AR ≈ 0.72-0.73 (0.5 mm BGA, 11.5 mil squircle apertures), transfer efficiency was slightly >100% with CV consistently under 5% — very high consistency, attributed to both paste quality and a polymer nanocoating inside the stencil apertures. T5 paste gave slightly higher deposit volumes than T4 (tighter particle packing, greater pump-out propensity of smaller particles).
- At AR ≈ 0.63 (0.4 mm BGA, 10 mil apertures), TE was again slightly >100% but lower than the 0.5 mm case, and CV was higher (still <10%).
- **Aperture shape**: squares deposit the most volume but show the most variability (paste sticks in corners); circles deposit less volume with similar variability; "squircles" (squares with rounded corners) deposit more volume than circles or squares *and* show less variability, especially after long pause times.
- **NSMD (copper-defined) vs. SMD (mask-defined) pads**: NSMD pads give higher volume but considerably more variability, due to gasketing/pump-out issues, especially at 1:1 aperture:pad ratio; SMD/mask-defined pads significantly reduce both volume and variability by improving gasketing.
- **Fresh vs. aged paste**: no substantial volume difference at time 0, but aged pastes (2 weeks unrefrigerated) showed increasing CV divergence at 60/90 min pause times (not reported as a volume shift) — attributed to flux/surface-oxide interaction accelerating at room temperature.
- **Slump/bridging**: counter-intuitively, aged paste showed *fewer* bridges than fresh paste (T4: 17 fresh vs. 0 aged; T5: 3 vs. 2; T6: 23 vs. 1 bridge, out of 15 patterns each) — attributed to paste thickening from flux/oxide interaction during room-temperature storage. All observed bridges were at the finest 4 mil (0.1 mm) line/space spacing, with no directional (horizontal/vertical/angled) trend.
- Reducing mesh size from T4 to T5 gave only a modest TE/consistency benefit at AR < 0.66, judged marginal and possibly negated by real production variability and the added cost/supply-chain burden of sourcing finer mesh paste; finer mesh also modestly worsened pause-to-print TE stability over time (mitigable by kneading after long pauses).
- Type 6 powder requirements were still under development at time of writing, though noted as well-suited to newer solder paste jetting/dispense processes rather than stencil printing.

## Key Quotes
> "The key to successfully printing AR <0.66 is a robust process foundation... Achieving similar results in a production environment is possible but not probable." — Conclusions

> "NSMD pads provide more paste volume with considerable variability. Mask defined pads significantly reduce both paste volume and deposit variability." — Conclusions

## Connections
- [[StencilPrinting]] — directly extends this concept's aperture-design and area-ratio guidance with powder-size and aperture-shape (circle/square/squircle) data.
- [[SolderPasteInspection]] — describes SPI measurement-threshold tuning (15 µm vs. typical 30-40 µm) to isolate powder-mesh effects from PCB topography noise.
- [[SolderPaste]] — SAC305 paste across three IPC particle-size classes (T4/T5/T6), plus fresh-vs-aged storage effects on flux/oxide interaction.

## Contradictions
- Complements rather than contradicts [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]]'s SMD/NSMD finding: that source attributed the SMD < NSMD *measured* solder-thickness difference to an SPI algorithm artifact. This source adds a distinct, physically real mechanism pointing the same direction — NSMD/copper-defined pads genuinely deposit more (and more variable) paste volume due to gasketing/pump-out at 1:1 aperture:pad ratios. Both effects likely compound in practice; worth noting in [[SolderPasteInspection]] that the SMD/NSMD deposition gap has at least two independent causes (measurement artifact + real gasketing physics), not one.
