---
title: "Diagnosing 0201 Tombstoning: Volume Balance, Heating Balance, and a Confounded Change"
type: synthesis
tags: [tombstoning, 0201, nsmd, smd, spi, reflow, customer-case, troubleshooting]
sources: [43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-, e39-s05-03-timothy-o-neil-pdf, solder-paste-sierra-circuits, solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]
last_updated: 2026-12-12
---

# Diagnosing 0201 Tombstoning: Volume Balance, Heating Balance, and a Confounded Change

**Question answered:** A customer sees 0201 tombstoning at about 1 in 500. They recently changed paste, powder type and stencil in one move, and suspect the paste. Why does pad-to-pad paste consistency matter, what do you ask before discussing paste, which patterns separate the causes, which SPI metric settles the print question, and how do you untangle the confounded change?

## 1. What tombstoning is

Tombstoning is a **force imbalance between the two ends of a chip part**. When solder on one pad melts and wets first, or pulls harder, its surface tension lifts the other end before that joint can anchor it ([[PostReflowDefects]]). An 0201 weighs almost nothing, so a small imbalance is enough.

Two things feed the imbalance:
- **Wetting force.** More solder on one pad gives a bigger fillet that pulls harder.
- **Melt timing.** The pad that reaches liquidus first pulls first. On an 0201, milliseconds matter.

At about 1 in 500 (2,000 ppm), the picture fits a **marginal process** where the imbalance occasionally crosses a threshold, not a hard defect.

## 2. Why pad-to-pad volume consistency matters, and the NSMD link

0201 deposits are tiny, so a volume swing that is noise on an 0603 is a large share of the deposit. 0201 apertures also sit near the area-ratio release limit ([[bga-area-ratio-powder-type-stencil]], [[SolderPowderParticleSize]]), so transfer efficiency already varies.

NSMD pads add to this ([[key-factors-stencil-printing]], [[e39-s05-03-timothy-o-neil-pdf]]):
- **Geometry.** On an NSMD pad the mask opening is larger than the copper, leaving a ring of bare laminate around the pad. On an SMD pad the mask overlaps the copper edge.
- **Gasketing.** With a 1:1 aperture, the stencil edge sits over the copper edge on NSMD pads, with the open clearance ring just beyond it. Nothing seals there. On SMD pads the stencil seals on continuous mask.
- **Pump-out.** Squeegee pressure pushes paste sideways into that ring. The deposit gains volume, and the amount changes with squeegee pressure, viscosity, stencil-underside cleanliness and mask-to-copper registration.
- **Why it matters for tombstoning.** Mask misregistration moves the clearance ring relative to both pads of the pair at once, so one pad can seal worse than the other. That can give a **systematic** left-right volume difference, which sets up the imbalance.

*The registration-asymmetry argument is engineering reasoning, not a finding from an ingested source.*

## 3. First three questions, before any word about paste

1. **What changed, and when did it start?** A new board fab or lot, stencil, paste lot, profile edit, line or oven, or has it been like this since NPI? If it started on a date, the cause is whatever changed on that date.
2. **Is it random or patterned?** All 0201s or specific refdes (reference designators, the part labels such as C47)? Does the same end lift? Does it follow orientation or panel position? The same end of the same refdes points to design or local thermal causes. Random failures across all 0201s point to the process.
3. **What data exists?** SPI volume per pad, pad definition (NSMD/SMD) and dimensions, aperture size and stencil thickness, placement offsets. If there's no SPI data, getting it is the first recommendation.

## 4. Two patterns that point away from paste

| Pattern | What happens in reflow | Signature to look for |
|---|---|---|
| **Copper imbalance**: one pad ties into a ground plane, the other to a thin trace | The plane draws heat away, so the trace-side pad reaches liquidus first, wets and pulls | The **plane-side end lifts**, on the same refdes every time |
| **Oven orientation**: long axis parallel to conveyor travel | The leading pad enters hotter air first and melts first | The **trailing end lifts**; parts placed perpendicular to travel rarely tombstone |

[[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]] names uneven reflow heating and pad-design asymmetry as tombstoning causes. *The specific lifted-end predictions are standard engineering reasoning, not stated in an ingested source.*

## 5. The SPI metric

Not "SPI volume." For each 0201, compute the **signed pad-to-pad volume imbalance**, (V_A − V_B) ÷ the pair's mean volume, and compare its distribution for **failing vs. passing parts by refdes**. The sign shows whether the heavier pad stayed down or lifted.

This matches the production data in [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]], where tombstoning tracked the **difference** in volume between a part's two pads (≥ 0.0102 mm³ on a 0603), not the absolute volume on either pad.

**If failing and passing parts show the same imbalance**, the deposit is not what separates them. The cause moves from *how much paste lands* to *how each pad heats*, which makes the copper and oven patterns in section 4 the lead hypotheses. One caveat: SPI measures volume, not wetting speed. A faster-wetting new paste can magnify a thermal imbalance the old paste tolerated, so a flat SPI result clears the deposit but not the paste entirely.

## 6. The confounded change

The customer changed **paste chemistry, powder type and stencil at once**. Each can move tombstoning on its own:
- **Paste/flux chemistry** changes wetting speed and force at melt.
- **Powder type** changes release from small apertures, and melt/coalescence speed.
- **Stencil** changes aperture size, thickness and area ratio, so volume and its consistency.

They also interact (finer powder only helps release where the area ratio was the limit). With one before/after comparison, any of the three, or a combination, explains the data equally well, so "the paste is the problem" can't be proved or disproved.

The low rate makes it harder. At ~1 in 500, about 5,000 0201 **placements** per leg give roughly ten events. Count placements, not boards.

**What to ask for:**
1. **The free check first.** Map existing failures by refdes, lifted end and orientation. If the copper or oven pattern shows up, that is the root cause; the paste change only changed the margin.
2. **A split run, one variable at a time.** New paste on the old stencil; old paste on the new stencil; same profile, line and board lot. Powder type moves with the paste product, so it rides with the paste leg.
3. **A two-thermocouple profile** on a failing refdes, one per pad, to measure the time difference to liquidus directly.

## Contradictions and open points

- [[PostReflowDefects]] describes tombstoning as caused by volume difference between pads. [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]] links tombstoning to the pad-to-pad **difference** in volume (only ten tombstoned parts), yet concludes that most tombstones and opens were **not** due to "inappropriate" volume. *(Corrected 2026-12-12: this line said the paper blamed component and lead issues for tombstoning. It says that about **opens**.)* These are compatible with this page: volume imbalance is one input, and heating imbalance is another. Neither source covers 0201s.
- The ~5,000-placements-per-leg figure is a rough Poisson estimate, not from a source.

## Related

- [[key-factors-stencil-printing]] — NSMD vs. SMD, gasketing and pump-out in full.
- [[SolderPasteInspection]], [[StencilPrinting]], [[ReflowSoldering]], [[PostReflowDefects]]
- [[cold-paste-condensation-solder-balling]] and [[rol1-halides-vs-rohs]] — the other cases in this lesson series.
