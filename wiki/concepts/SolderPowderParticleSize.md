---
title: "Solder Powder Particle Size (IPC J-STD-005 Types)"
type: concept
tags: [solder-powder, ipc-j-std-005, particle-size, fine-pitch]
sources: [e39-s05-03-timothy-o-neil-pdf, solder-paste-wikipedia, solder-paste-type-3-vs-type-4-vs-type-5-pcbcart, solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb, solder-paste-type-3-vs-type-4-vs-type-5, solder-powder-types-3-4-5-6-7-indium-corporation, understanding-solder-paste-powder-sizes, what-is-solder-paste-koki-company-limited, optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s, precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding, solder-paste-sierra-circuits, deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo, does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]
last_updated: 2026-12-06
---

# Solder Powder Particle Size (IPC J-STD-005 Types)

## Definition
IPC J-STD-005 classifies solder alloy powder into Types 1-8 by mesh size and particle diameter range. Finer types (higher number) enable printing smaller stencil apertures for fine-pitch/miniaturized components, at the cost of increased surface-area-to-volume ratio and thus greater oxidation susceptibility.

## Full IPC J-STD-005 Classification (Types 1-8)
Per [[solder-paste-wikipedia]]'s reproduction of the official table (max size = no particle larger than; avg size approximate):

| Type | Mesh (lines/in) | Max size (µm) | Particle range (µm, 80% min.) | Min size (µm) |
| --- | --- | --- | --- | --- |
| 1 | — | 150 | 150-75 | 20 |
| 2 | −200/+325 | 75 | 75-45 | 20 |
| 3 | −325/+500 | 45 | 45-25 | 20 |
| 4 | −400/+635 | 38 | 38-20 | 20 |
| 5 | −500/+635 | 30 | 25-10 | 10 |
| 6 | −635 | 20 | 15-5 | 5 |
| 7 | — | 15 | 11-2 | — |
| 8 | — | 11 | 8-2 | — |

## Additions and caveats (2026-09-19)
- **Finer types, and label variants**: [[understanding-solder-paste-powder-sizes]] says the scale runs to **Type 10 (1–3 µm)**, with Type 1 at 75–150 µm; the uncited [[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]] also lists Type 10 (1–3 µm) but no Type 9. Sources also label Type 5 as 15–25 µm ([[what-is-solder-paste-koki-company-limited]], [[understanding-solder-paste-powder-sizes]], [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]]) versus 25–10 µm in the table above; ranges in the finer types are labelled inconsistently across sources.
- **Provenance**: in 2010 Indium noted that the J-STD-006B powder table was removed in the Oct 2009 reissue, leaving J-STD-005 (Task Group 5-24b, first published 1995) to define types, that Types 5–7 were "general industry accepted size ranges for development purposes", and that the three IPC TM-650 particle-size methods (2.2.14, 2.2.14.1, 2.2.14.2) had reproducibility or sampling problems; a "Type 4.5" hybrid was floated ([[solder-powder-types-3-4-5-6-7-indium-corporation]]). Later sources reproduce tables without saying which revision.
- **Ball-rule variants**: five particles across the aperture (five-ball; used above, in [[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]] and AIM's guidance) versus six (Indium's Type 7 table: minimum aperture T3 270, T4 230, T5 150, T6 90, T7 66, T8 48 µm; and the ~6× flow-path rule for printing/dispensing in [[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]]). The five-ball values would be T3 225, T4 190, T5 125, T6 75, T7 55, T8 40 µm. The Type 7 paper itself uses both (a six-particle table and a 55 µm five-ball limit), and its 60 µm apertures print well, close to that limit.
- **Surface-area penalty**: ~+20% (T4) and ~+75% (T5) vs. T3 per [[solder-paste-type-3-vs-type-4-vs-type-5]]; Indium's table gives relative surface area T3 1.0, T4 1.2, T5 1.9, T6 3.7, T7 5.6, T8 8.1. *Added 2026-12-06:* these are geometric estimates from an assumed mean size, not measurements. Bastow's Indium table uses range midpoints (T3 35, T4 29, T4.5 26, T5 20, T6 10 µm) and gets T4 1.21, T4.5 1.35, T5 1.75, T6 3.50 ([[does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]]), which explains the +75% vs. 1.9× split. The same paper found no measurable effect of powder size on no-clean residue SIR. Finer powder means shorter shelf/stencil life, more graping/balling, higher cost and non-wetting risk ([[what-is-solder-paste-koki-company-limited]]); "use the largest powder size that works" ([[understanding-solder-paste-powder-sizes]]).
- **Type 5–7 in jetting**: dedicated jetting pastes are Type 5–7 (Type 6 SAC305 common); see [[SolderPasteJetting]].

## Application / Pitch Guidance
Per [[solder-paste-type-3-vs-type-4-vs-type-5-pcbcart]] and [[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]] (figures consistent within normal rounding across both sources):
- **Type 3**: standard SMT, components ≥0.65 mm pitch; matched to stencil apertures ≥0.65 mm; balance of cost/performance but unsuitable below ~0.5 mm pitch (clogging/bridging risk increases).
- **Type 4**: precision/fine-pitch applications (smartphones, tablets, dense layouts; 0201, QFP, BGA), roughly 0.4-0.65 mm pitch; apertures ~0.5 mm or smaller; improves print definition and reduces bridging vs. Type 3 on fine-pitch work.
- **Type 5**: ultra-fine-pitch <0.4 mm (chip-scale packages, micro-BGA, 01005); apertures down to 0.3 mm or less; requires advanced stencil technology (laser-cut/electroformed with nano-coatings) and tighter environmental control — see [[StorageHandling]].

## Key Aspects
- Common SMT powder types: Type 3 (45-25 µm), Type 4 (38-20 µm), Type 5 (~25-10 µm), Type 6 (~15-5 µm) — finer types trending toward ultra-fine-pitch and jetting/dispense applications rather than traditional stencil printing.
- **"5-Ball Rule"**: minimum printable aperture ≈ 5× the largest particle diameter present in a given powder type.
- **Area ratio (AR)** = aperture area / aperture wall area. Industry guideline: AR > 0.66 for reliable release with standard (T3) paste; finer powders (T4, T5) can extend reliable printing to somewhat lower ARs, though [[e39-s05-03-timothy-o-neil-pdf]] found the *marginal* benefit of T4→T5 was modest and required a tightly controlled process to realize.
- Finer particle size increases susceptibility to oxidation (affecting shelf life/reflow) and shows a modestly worse pause-to-print transfer-efficiency degradation over time compared to coarser powder.
- Fresh vs. room-temperature-aged paste: aging accelerates flux/surface-oxide interaction, which can increase print-volume variability (CV) at longer in-process pause times without necessarily shifting average deposit volume, and can also *reduce* slump/bridging due to paste thickening.

## Connections
- [[StencilPrinting]] — powder size interacts directly with aperture design (area ratio, 5-Ball Rule) to determine printability; fine-pitch aperture design detail (nano-coating, reduction ratios) in [[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]].
- [[SolderPaste]] — powder type is a core formulation parameter of conventional SAC-family solder paste.
- [[IPC]] — J-STD-005 is the governing standard for this classification.
- [[StorageHandling]] — finer powder types carry greater oxidation sensitivity and tighter storage/environmental requirements.

## Sources
- [[e39-s05-03-timothy-o-neil-pdf]] — controlled DOE comparing T4/T5/T6 SAC305 paste print performance across pad geometry, aperture shape, pause time, and paste age.
- [[solder-paste-wikipedia]] — full official J-STD-005 Types 1-8 classification table.
- [[solder-paste-type-3-vs-type-4-vs-type-5-pcbcart]] — Type 3/4/5 pitch and aperture application guidance.
- [[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]] — fine-pitch particle-type selection and stencil design guidance for hobbyist/precision work.
- Added 2026-09-19: [[solder-paste-type-3-vs-type-4-vs-type-5]] (transfer efficiency, surface area), [[solder-powder-types-3-4-5-6-7-indium-corporation]] (standards provenance), [[understanding-solder-paste-powder-sizes]] (Types 1–10), [[what-is-solder-paste-koki-company-limited]] (types table, cost/wetting trade-offs), [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]] (Types 6–8, six-ball rule, surface-area table), [[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]] (flow-path rule), [[solder-paste-sierra-circuits]] (identical Types table), [[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]] (uncited).
- Added 2026-12-06: [[does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]] (theoretical surface-area method; SIR vs. powder size).
