---
title: "Solder Paste: Type 3 vs. Type 4 vs. Type 5 (FCT Solder)"
type: source
tags: [powder-size, type-3, type-4, type-5, transfer-efficiency, stencil-coating, vendor-blog]
date: 2018-01-10
source_file: raw/solder-paste-type-3-vs-type-4-vs-type-5.md
---

## Summary
A short FCT Solder blog post (10 Jan 2018) explaining why to move from Type 3 to Type 4 or 5 paste, with transfer-efficiency and surface-area trade-offs. It shares a title with the PCBCart article already in the wiki ([[solder-paste-type-3-vs-type-4-vs-type-5-pcbcart]]) but is a different, more quantitative document. Its charts (transfer efficiency vs. area ratio) and the J-STD-005A table excerpt did not survive the scrape.

## Key Claims
- Powder types are defined in IPC J-STD-005 (the source cites J-STD-005A, Feb 2012, Table 3-2); e.g. Type 3 is mainly 25–45 µm.
- **Use cases**: Type 3 down to 0402 (imperial); most users prefer **Type 4 for 0201, 01005, micro-BGAs**; Type 5 for smaller work or where Type 4 does not print adequately.
- **Transfer efficiency** was measured for no-clean lead-free T3/T4/T5 pastes over stencil area ratios from 0.38 to 0.80: T5 > T4 > T3, with the difference becoming less distinct at smaller area ratios.
- **Stencil technology** compounds the effect: fine-grain laser-cut steel stencils with **NanoSlic Gold** coating give a "dramatic" transfer-efficiency gain with Type 4/5 paste.
- **Surface area**: for equal mass, Type 4 has roughly 20% more powder surface area than Type 3, Type 5 roughly 75% more. Reaction rate is proportional to surface area, so T4/T5 pastes typically have **shorter shelf life** and can show more **random solder balling and graping**, though newer T4 pastes generally perform equal to or better than T3 after reformulation.

## Key Quotes
> "Newer Type 4 solder pastes typically perform equal to or better than Type 3 solder pastes." — closing of the surface-area section

## Connections
- [[SolderPowderParticleSize]] — pitch/component guidance and surface-area trade-off.
- [[StencilPrinting]] — stencil coating and transfer efficiency.
- [[StorageHandling]] — shelf-life penalty of finer powder.
- [[e39-s05-03-timothy-o-neil-pdf]] — controlled DOE on the same T4/T5 comparison.

## Contradictions
- Surface area: this source says T5 has ~75% more than T3, whereas [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]] tabulates 1.9× (i.e. +90%); T4 is +20% in both. The values differ by how mean particle size is taken. *Resolved 2026-12-06:* [[does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]] shows the method (range midpoints, giving T4 1.21 and T5 1.75), which matches this source; the Type 7 paper's 1.9× uses an unstated, smaller effective size. Both are geometric estimates.
- Its finding that the T4→T5 advantage shrinks at small area ratios matches [[e39-s05-03-timothy-o-neil-pdf]]'s caution that the benefit is marginal.
- Component guidance (T3 down to 0402) differs from [[solder-paste-type-3-vs-type-4-vs-type-5-pcbcart]]'s pitch-based rule (T3 ≥0.65 mm pitch); the two use different criteria (package size vs. pitch).
