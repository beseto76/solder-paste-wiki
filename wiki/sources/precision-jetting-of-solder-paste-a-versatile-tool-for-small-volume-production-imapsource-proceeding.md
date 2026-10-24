---
title: "Precision Jetting of Solder Paste – A Versatile Tool for Small Volume Production (Fraunhofer IZM)"
type: source
tags: [jetting, rheology, dispensing, flux-content, research-paper, mycronic, vermes]
date: 2026-09-19
source_file: raw/precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding.md
---

## Summary
A 2014 IMAPS conference paper (Becker et al., Fraunhofer IZM / TU Berlin, with Vermes Microdispensing; the `date` above is the ingest date) studying what makes a solder paste printable, dispensable or jettable, using rheology. Seven SAC305 pastes (three jettable, two dispensable, two printable) are compared; a printable paste is then made dispensable by adding flux. This is the wiki's only primary-research source on jetting. Figures and some table cells were flattened in the raw scrape (image placeholders, garbled axis text).

## Key Claims
- **Process context**: printing wins for mass production on planar substrates; jetting/dispensing are tool-less and suit 3D substrates (MID) and small-scale production. Mycronic (formerly Mydata) MY500 jets dots down to **350 µm** at ~800,000 dots/h, on boards to 508 × 508 mm, but only with dedicated jettable pastes.
- **Shear rates** (Hagen–Poiseuille, paste density 7.4 g/cm³): printing 1–10 s⁻¹; dispensing 10 to several hundred s⁻¹; jetting through thin nozzles >10³ s⁻¹ (20,650 s⁻¹ for a 0.1 mm bore at 15 mg/s); <1 s⁻¹ in the feed hose.
- **Particle-size rule**: for printing and dispensing the smallest flow-path dimension should be ~6× the largest particle; no such rule exists for jetting, but tappet impact can mechanically alloy oversized particles and clog the valve.
- **Compositions (Table 2)**: jettable J1–J3: Type 5 (10–25 µm, max 30), 85–87 wt% solder, 55–59 vol% flux; dispensable D1: T5, 83.3 wt%, 62 vol% flux; D2: T3, 85 wt%, 59 vol%; printable P1: T3, 88.5 wt%, 52 vol%; P2: T4, 88.3 wt%, 52 vol%. **Printable pastes have the lowest flux content**; jettable/dispensable pastes have more low-viscosity flux, giving much lower viscosity at low shear rates.
- **Rheology**: all pastes shear-thin similarly across 10⁻²–10 s⁻¹; above ~10 s⁻¹ cohesion breaks down in the rheometer. None of the jettable/dispensable pastes was "rheologically suited" to jetting by rheometer criteria, and filament-breakup (capillary) tests gave no easy correlation. A jettable paste thins slowly and continuously under sustained shear (thixotropy) over 30 min, while moderate up-down-up shearing over ~45 min had almost no effect.
- **Dispensing tests** (510 µm needle): printable P1 clogged even though its max particle was ~10× smaller than the needle; failure mode was solder particles blocking the needle then flux pumping out. Adding flux to P1 (59 and 62 vol%) made it dispense without clogging with uniform dot size, showing flux matrix content governs processability.
- **Dot statistics over 5,000 dots**: D1 (lower viscosity) ≈620 µm ±20; jettable J1 ≈520 µm ±40 overall, with a bimodal distribution: first ~1,000 dots ≈570 µm, then stabilized at ≈510 µm ±10.
- **Jet valves**: in nozzle-tappet (Vermes MDS 3200A piezo) systems the droplet forms when the tappet slams closed; particle deformation from spheres to flakes and film formation at the impact point causes clogging. Modified nozzle/tappet geometry plus finer, spherical Type 5 powder now let jettable Type 5 paste run on a standard valve, giving <500 µm droplets.

## Key Quotes
> "...increasing flux content of printable pastes is a possible way to make it available for alternative processing – dispensing and possibly also jetting." — Section IV conclusion

## Connections
- [[SolderPasteJetting]] — main concept page drawing on this paper.
- [[SolderPasteRheology]] — shear-rate ranges and thixotropy in jetting vs. printing.
- [[SolderPowderParticleSize]] — Type 3/4/5 comparison and the ~6× flow-path rule.
- [[Mycronic]] — MY500 jetting system.
- [[rehology-wetting-characterizations-flux-smta-pdf]] — complementary rheology characterization of paste.

## Contradictions
- Extends rather than contradicts [[e39-s05-03-timothy-o-neil-pdf]]: that DOE treats finer powder as a printing lever; this paper shows finer/spherical powder plus higher flux fraction is what enables jetting.
- Its ~6× flow-path rule is consistent with the six-particle rule in [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]] but differs from the "5-Ball Rule" recorded in [[SolderPowderParticleSize]].
- The 2014 vintage means the "few certified jettable pastes" limitation is dated: [[solder-paste-jetting-and-jet-printing-solution-essemtec-ag]] lists eight paste makers as recommended for jetting.
