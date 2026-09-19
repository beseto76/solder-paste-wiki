---
title: "Optimizing Type 7 Solder Paste Formulation and Compatibility with Assembly Technology for Sub-75µm SiP Applications"
type: source
tags: [type-7, sip, fine-pitch, stencil, cleanability, indium, research-paper]
date: 2026-09-19
source_file: raw/optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s.md
---

## Summary
A materials-supplier technical paper (Evan Griffith, Indium Corporation) on printing Type 7 solder paste through ≤75 µm stencil apertures for System-in-Package (SiP) assembly, covering powder, flux, rheology, stencil technology and cleanability of a novel semi-aqueous-cleanable paste. Undated (latest reference is 2019; `date` above is the ingest date). Most figures were lost in the scrape (about 40 image placeholders), so quantitative results are described only in prose.

## Key Claims
- **SiP drivers**: miniaturization from 01005 and 008004 to 0050025 passives; printing moves from Type 3/4 to Types 5–8 with thinner stencils and tighter deposit variability; insufficient print deposit is the common failure mode, incorrect formulation at tight pitch causes bridging; warpage of thin substrates is another yield loss.
- **Powder table (Table 1)** with minimum stencil aperture and relative surface area (baseline Type 3 = 1.0): T3 25–45 µm, 270 µm, 1.0; T4 20–38, 230, 1.2; T5 15–25, 150, 1.9; T6 5–15, 90, 3.7; T7 2–11, 66, 5.6; T8 2–8, 48, 8.1. The minimum apertures follow a rule of **six particles across the aperture**.
- **Flux systems** compared: no-clean (20–60% residue), ultra-low residue (ULR, 0–10%, no cleaning needed, good underfill/mold-compound compatibility), water-soluble (must be cleaned). **Flux homogeneity**: post-processing that removes air bubbles and abnormalities improves transfer efficiency at ~100 µm apertures.
- **Semi-aqueous cleanable flux**: saponifier/semi-aqueous solutions have lower surface tension than pure DI water, allowing cleaning under ~60 µm standoff heights and <100 µm pitch, where water-soluble residues are hard to remove. A cleaning test (95% DI water / 5% semi-aqueous solution, 50 °C, 7 min sonication, then 1 min DI rinse) left no residue for the novel paste.
- **Rheology/behavior**: finer powder raises viscosity; slump depends on metal load (low load slumps, high load has high yield stress and poor fill/release); tackiness rises as powder shrinks but T7 stayed stable over 24 h at 50% RH; stencil life of 4–8 h is normally required, and finer powder oxidizes faster, thickening paste, clogging apertures and sticking to squeegees. Response-to-pause showed no significant print change after a 1 h pause at 75 µm apertures.
- **Stencil study**: 30 µm laser-cut, 35 µm electroform and 40 µm laser-cut stencils compared at similar area ratios (20 boards each): the two laser-cut stencils outperformed electroform, thinnest best; 60 µm aperture printing is feasible with laser-cut stencils.
- **Print test**: 200 × 60 × 0.5 mm test vehicle, 20,000 ENIG pads, 50–150 µm pitch, no solder mask (a ~25 µm mask height hurts transfer efficiency), 30 µm nano-coated laser-cut stencil, ~5,000 deposits per aperture. At 60 and 90 µm apertures the novel T7 paste gave consistent low-standard-deviation printing and high Cpk, with no start-up strokes after pauses; 60 µm is close to the 55 µm "five-ball" limit (11 × 5 µm).
- **Bridging**: 008004 components at 100% pad-size apertures were placed with no component-to-component bridging down to 50 µm pad spacing.

## Key Quotes
> "In order to achieve the maximum benefits of this type of solder paste, process setup and tooling selection, such as stencil technology, is just as important as material selection in order to achieve a high-yield process." — Conclusion

## Connections
- [[SolderPowderParticleSize]] — Types 6–8 data, surface-area ratios, ball-rule variants.
- [[StencilPrinting]] — stencil thickness/type, nano-coating, solder-mask effect.
- [[FluxChemistry]] — ULR and semi-aqueous-cleanable flux additions.
- [[SolderPasteRheology]] — powder size vs. viscosity, slump, tack, stencil life.
- [[IndiumCorporation]] — author's company.
- [[e39-s05-03-timothy-o-neil-pdf]] — printing DOE at T4–T6; this paper extends to T7.

## Contradictions
- **Internal**: the table uses a six-particle rule, but the print test invokes the "five-ball rule" (T7 max aperture 55 µm). The wiki's [[SolderPowderParticleSize]] records 5×; the six-particle version is used elsewhere ([[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]]). Recorded as a variant, not resolved.
- Size ranges for Types 5–8 differ slightly from the Wikipedia-derived table in [[SolderPowderParticleSize]] (e.g. T5 15–25 µm here vs. 25–10 µm there; T8 2–8 µm vs. 8–2 µm with 11 µm max there); the paper cites IPC J-STD-005A.
- Supplier paper: cleanliness and printability claims come from the developer's own tests.
