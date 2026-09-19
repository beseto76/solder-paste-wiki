---
title: "Solder Paste: Type 3 vs Type 4 vs Type 5 (PCBCart)"
type: source
tags: [ipc-j-std-005, particle-size, stencil-printing, fine-pitch]
date: 2025-11-27
source_file: raw/solder-paste-type-3-vs-type-4-vs-type-5-pcbcart.md
---

## Summary
A PCB-assembly vendor blog post (PCBCart) explaining IPC J-STD-005 solder-paste particle-size Types 3, 4, and 5, their application ranges, and their interaction with stencil aperture design, plus practical handling and troubleshooting tips. More application/selection-oriented than the DOE-based particle-size source already in the wiki.

## Key Claims
- **Type 3** — 20–45 µm particles; standard SMT, components ≥0.65 mm pitch; balance of cost/performance; larger particles reduce stencil-clogging risk but are unsuitable below 0.5 mm pitch.
- **Type 4** — 20–38 µm particles; precision applications (smartphones/tablets, dense layouts); suited to apertures ≤0.5 mm, improving print definition and reducing bridging risk on fine-pitch assemblies.
- **Type 5** — 10–25 µm particles; ultra-fine-pitch (<0.4 mm), chip-scale packages, micro-BGAs; requires advanced stencil technology and is more environmentally sensitive; reserved for cutting-edge electronics where cost is justified.
- **Aperture matching**: Type 3 ↔ apertures ≥0.65 mm; Type 4 ↔ ~0.5 mm apertures; Type 5 ↔ apertures down to 0.3 mm or less.
- **Selection factors beyond particle size**: alloy composition (SAC305 = 96.5/3/0.5 cited, consistent with other sources), flux type (no-clean for cleanup minimization vs. water-soluble for high-reliability thorough cleaning), viscosity/thixotropy, and storage/shelf life — finer powders (Type 4/5) are more oxidation-sensitive and need cooler, more controlled storage.
- **Practical/environmental guidance**: recommends 20–25 °C, 40–60% RH as the controlled environment for "optimum paste performance and shelf life" (context suggests this describes production-floor/printing-room ambient conditions, not refrigerated storage — see Contradictions). Recommends refrigerating paste when not in use and allowing it to reach room temperature before opening to avoid condensation.
- **Common troubleshooting tips**: aperture clogging → proper stencil design + regular cleaning; insufficient paste volume → check stencil thickness/aperture size/paste temperature-viscosity; bridging on fine pitch → optimize aperture design with matched finer paste; slumping → improve storage-driven viscosity control or select a more thixotropic paste.

## Key Quotes
> "An appropriately matched solder paste type and stencil design are key to minimizing defects such as insufficient solder volume or bridging."

## Connections
- [[SolderPowderParticleSize]] — directly extends the existing IPC J-STD-005 particle-size concept page with explicit pitch/aperture application guidance that the DOE-focused source didn't cover.
- [[StencilPrinting]] — aperture-size-to-particle-type matching guidance.
- [[FluxChemistry]] — brief mention of no-clean vs. water-soluble flux selection as a paste-selection factor.
- [[StorageHandling]] — storage/environmental-control recommendations for finer powder types.

## Contradictions
- **Possible tension on storage conditions**: this source recommends "20-25°C, 40-60% relative humidity... for optimum paste performance and shelf life" in its Practical Tips section, which — read literally as *storage* guidance — sits in tension with [[solder-paste-wikipedia]]'s standard refrigerated-storage figure (0–10 °C) and [[solder-paste-storage-handling-best-practices-indium-corporation]]'s refrigerate-until-use guidance (the same source also separately recommends refrigeration). Most likely this 20-25°C/40-60%RH figure describes the *ambient printing-room* environment (where paste is actively being used/printed), not cold storage — but the source's wording doesn't clearly disambiguate the two. Flagged for clarification if a future source addresses production-floor climate control explicitly.
- Type ranges (Type 3: 20-45 µm here vs. 45-25 µm in the existing [[SolderPowderParticleSize]] page derived from [[e39-s05-03-timothy-o-neil-pdf]] and the official IPC table in [[solder-paste-wikipedia]]) are consistent within normal rounding of the same J-STD-005 spec — no real conflict.
