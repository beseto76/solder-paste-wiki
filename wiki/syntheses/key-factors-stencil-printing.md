---
title: "Key Factors in the Stencil Printing Process"
type: synthesis
tags: [stencil-printing, smt, process-parameters]
sources: [43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-, e39-s05-03-timothy-o-neil-pdf, ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots, rehology-wetting-characterizations-flux-smta-pdf]
last_updated: 2026-08-14
---

# Key Factors in the Stencil Printing Process

**Question answered:** What are the key factors in the stencil printing process?

Stencil printing is where most SMT trouble starts — industry estimates cited across the wiki put **50-70% of all soldering defects** at this single process step [[StencilPrinting]] [[PostReflowDefects]]. The key factors fall into five groups:

## 1. Printing process parameters
- **Printing pressure**: higher pressure → *less* deposition, because excess pressure "scoops" paste back out of the aperture.
- **Squeegee direction/mechanics**: front vs. rear squeegee can deposit significantly different volumes purely from fixture/alignment differences, not a fundamental physical law.
- **Travel distance to the print start**: insufficient distance before the aperture leaves paste un-rolled and irregular, increasing variation.
- **Board-edge proximity**: fixture-induced gaps between stencil and board near the edges cause excess deposition there.
- **First-print effect**: the first ~2 boards after loading fresh paste under-deposit due to air blisters — test prints are recommended before a production run.

## 2. Stencil and aperture design
- **Aperture orientation**: apertures parallel to the print direction (0°) outperform 45° "vector print" — sharp corners at 45° impede paste release.
- **Aspect ratio** (aperture width ÷ stencil thickness) and **area ratio** (aperture area ÷ wall area): IPC-7525 recommends aspect ratio > 1.5 and area ratio > 0.66 for reliable release; higher ratios give more, less-variable transfer.
- **Aperture shape**: squares deposit the most volume but are the most variable (paste sticks in corners); circles are lower-volume with similar variability; "squircles" (rounded-corner squares) combine the best of both — higher volume, lower variability, especially after long pause times.
- **Pad definition**: NSMD (copper-defined) pads give more, more-variable volume from gasketing/pump-out at 1:1 aperture:pad ratio; SMD (mask-defined) pads give less, more-consistent volume — a real physical effect distinct from a separate SPI *measurement* artifact that also makes SMD pads read low ([[SolderPasteInspection]]).
- **Construction**: stencils are laser-cut, chemically-etched, or electroformed metal (brass, stainless steel, nickel), typically 4-12 mils thick, sometimes "stepped down" thinner locally for fine-pitch devices.

## 3. Solder powder / material selection
- **Powder mesh size** (IPC J-STD-005 Types 3-6, [[SolderPowderParticleSize]]): finer powder enables smaller apertures (the "5-Ball Rule": minimum aperture ≈ 5× the largest particle) but the practical gain from T4→T5 is modest and easily lost outside a tightly controlled process, while adding cost/supply-chain burden and oxidation risk.
- **Paste rheology** ([[SolderPasteRheology]]): paste/flux is non-Newtonian; low-shear viscosity has a workable window — too high causes *stringing* (can pull solder spheres off the deposit during release), too low causes *over-spread and bridging*. High-shear behavior needs a capillary rheometer, since paste spins off standard parallel plates at high metal loading.
- **Handling/storage**: paste must be stirred to uniform consistency, has a shelf life, degrades on the stencil as alcohols evaporate, and pot-life viscosity rises faster at higher storage temperatures.

## 4. Squeegee mechanics
Blade hardness matters directly: a too-soft blade flexes into the aperture during the stroke and pulls paste back out ("scooping") instead of leveling it off.

## 5. Downstream consequence — why these factors matter
Printing-stage volume/area problems map onto specific post-reflow defects [[PostReflowDefects]]: **solder shorts/bridging** correlate with excess volume/area (worse at fine pitch, 70% of defects in one 23,000-PCB study); **tombstoning** correlates with the *difference* in volume between a component's two pads, not absolute volume; **solder opens**, by contrast, often trace to component solderability/lead coplanarity rather than printing at all.

## Sources
- [[StencilPrinting]]
- [[SolderPasteInspection]]
- [[SolderPasteRheology]]
- [[SolderPowderParticleSize]]
- [[PostReflowDefects]]
- [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]]
- [[e39-s05-03-timothy-o-neil-pdf]]
- [[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]]
- [[rehology-wetting-characterizations-flux-smta-pdf]]
