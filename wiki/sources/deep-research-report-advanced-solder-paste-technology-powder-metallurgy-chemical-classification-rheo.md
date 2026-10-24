---
title: "Advanced Solder Paste Technology: Powder Metallurgy, Chemical Classification, Rheological Jetting, and Regulatory Dynamics (Deep-Research Report)"
type: source
tags: [synthesis-report, powder-size, flux, low-temperature, jetting, unverified]
date: 2026-09-19
source_file: raw/deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo.md
---

## Summary
An undated, unattributed "deep research" style report that synthesizes five topics: powder types, flux classification, low-temperature Sn-Bi alloys, jetting/rheology, and EU PFAS regulation, closing with a materials-selection table. **Reliability warning**: every paragraph carries `[cite: N]` markers, but no reference list survives in the file, so no claim can be traced. It appears machine-generated, and several of its claims conflict with the primary/vendor sources ingested alongside it. The wiki treats it as a low-reliability secondary summary: useful for cross-source structure, not as evidence. (The `date` above is the ingest date.)

## Key Claims (all unverified, as reported)
- **Powder table** with minimum stencil apertures by the five-ball rule: T1 >750 µm, T2 >375, T3 ~225, T4 ~190, T5 ~125, T6 ~75, T7 ~55, T8 <40, **T10 (1–3 µm) <15**. Type 4 dominates conventional SMT; Types 5–7 for SiP/microLED. Applying the five-ball rule keeps transfer efficiency above 80%.
- **Surface area**: for equal mass Type 4 has ~20% more than Type 3 and Type 5 ~75% more; finer powder shortens work life/shelf life and raises graping and random solder balling.
- **Flux vehicle** ≈10–12% of paste by weight; the J-STD-004 code table (RO/RE/OR/IN × L/M/H × 0/1 with halide bands: "0" <0.05% [500 ppm], L1 <0.5%, M1 0.5–2.0%, H1 >2.0%). Halide test moved to heated extraction + ion chromatography (IPC-TM-650 2.3.28.1) under J-STD-004B Amendment 1. Activity from Copper Mirror Test (IPC-TM-650 2.3.32) and SIR.
- **OR clarification**: OR is by weight of the largest non-volatile constituent, so zero-resin low-residue no-clean pastes are ORL0; useful before underfill or conformal coating.
- **Alloys**: SAC305 217/220 °C with 240–250 °C peaks; Sn42Bi57 138–139 °C with peaks 165–175 °C (~70 °C lower); microalloying with <1 wt% Ag/In/Ni refines Bi; hybrid "Durafuse" systems claim SAC305-level drop-shock.
- **Jetting**: stencil pastes have viscosities of 400,000–800,000 mPa·s; jetting pastes are shear-thinning with zero-shear viscosity "under 2,000,000 mPa·s"; equipment table gives Mycronic (1.6 nL / 230 µm min), Essemtec Shockwave (≤1,100,000 dots/h, >1.9 nL / >200 µm, Type 4–7), Vermes/Musashi. Jets deposit 1.6–1.9 nL droplets; tappet impact means fine Type 5–7 powders.
- **EU PFAS section (out of scope for this wiki)**: asserts PFAS "have historically been incorporated into solder paste flux packages as fluorinated surfactants, anti-slump additives, and specialized solvents" and includes a regulation table. Not pursued; no other wiki source covers PFAS.
- **Selection table**: Type 3 + ROL0 for ≥0.65 mm pitch; Type 4 + REL0 for 0.4–0.5 mm; Type 5/6 for <0.4 mm/SiP; microalloyed Sn42Bi57Ag1 for warpage-sensitive assemblies; Type 5/6 jetting paste for cavities; ORL0 for underfill-ready; PFAS-free for EU.

## Key Quotes
> "The historical approach of relying on a single Type 3 or Type 4 ROL0 paste across an entire production facility is no longer viable for modern electronics manufacturing." — Strategic Industry Outlook

## Connections
- [[SolderPowderParticleSize]], [[FluxClassification]], [[LowTemperatureSolder]], [[SolderPasteJetting]] — concept pages this report touches (each notes where it is uncorroborated).
- [[IndiumCorporation]] — PicoShot NC-6M is named in its jetting table.

## Contradictions
- **PFAS section is out of scope and uncorroborated**: the wiki's dedicated PFAS-regulation pages were removed at the user's request (2026-09-19), so nothing in the wiki supports or refutes this section.
- **Ball rule**: uses five-particle apertures (T3 225, T7 55) whereas [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]] tabulates six-particle values (T3 270, T7 66).
- **Jetting viscosity is internally incoherent**: it says stencil pastes are 400,000–800,000 mPa·s but jetting pastes "lower… under 2,000,000 mPa·s". Essemtec's 2,000,000 mPa·s figure is the *valve's* viscosity capability ([[solder-paste-jetting-and-jet-printing-solution-essemtec-ag]]), not a paste property. [[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]] shows jettable pastes are *lower*-viscosity because of more flux.
- **Essemtec rate**: 1,100,000 dots/h matches the reseller page ([[solder-paste-jetting-essemtec-sinerji-grup]]), not the manufacturer's 1,460,000.
- **Halide "0" definition**: <0.05% here; [[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]] tabulates 0.0%.
- **Surface area T5 +75%** copies [[solder-paste-type-3-vs-type-4-vs-type-5]]; [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]] gives 1.9×.
