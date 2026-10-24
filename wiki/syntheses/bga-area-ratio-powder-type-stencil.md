---
title: "BGA Area Ratio Check: Type 3 vs. Type 4 vs. Stencil Change (0.23 mm aperture, 0.1 mm stencil)"
type: synthesis
tags: [stencil-printing, area-ratio, powder-size, bga, customer-case]
sources: [e39-s05-03-timothy-o-neil-pdf, solder-paste-type-3-vs-type-4-vs-type-5, solder-paste-sierra-circuits, 43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-, deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]
last_updated: 2026-10-03
---

# BGA Area Ratio Check: Type 3 vs. Type 4 vs. Stencil Change

**Question answered:** A customer prints BGA sites through a 0.1 mm (4 mil) stencil with 0.23 mm round apertures. What is the area ratio, how is it derived, and should they stay on Type 3, move to Type 4, change the stencil, or some combination?

## 1. Area ratio of a circular aperture

Area ratio (AR) = the area of the opening ÷ the area of the aperture wall the paste has to release from ([[StencilPrinting]], [[SolderPowderParticleSize]]).

**Wall area.** A round aperture is a cylindrical hole through the foil. Unroll its wall and you get a rectangle whose length is the hole's circumference (π·d) and whose height is the foil thickness (t). So the wall area is **π·d·t**.

$$AR = \frac{\pi d^2/4}{\pi d\,t} = \frac{d}{4t}$$

| | Formula | Value (d = 0.23 mm, t = 0.10 mm) |
|---|---|---|
| Opening area | π·d²/4 | 0.0415 mm² |
| Wall area | π·d·t | 0.0723 mm² |
| **Area ratio** | d / 4t = 0.23 / 0.40 | **0.575** |

The wall area is almost twice the opening area. When the stencil lifts, the pad pulls paste out through the opening while the wall holds it back by friction, so release is unreliable. For a **rectangular** aperture (L × W), the same unrolling gives a wall area of 2(L+W)·t and AR = L·W / [2(L+W)·t] ([[solder-paste-sierra-circuits]]).

**Guideline:** IPC-7525 recommends **AR > 0.66** (and aspect ratio > 1.5) for reliable release with Type 3 paste ([[IPC]], [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]]). At 0.575 this aperture is about 13% below the threshold, so expect low transfer that varies a lot between prints.

## 2. Powder-size check (ball rule)

| Powder | Size range | Five-ball minimum aperture | Six-ball minimum (Indium) | Margin at 230 µm |
|---|---|---|---|---|
| Type 3 | 25–45 µm | 225 µm | 270 µm | Just passes five-ball; **fails** six-ball |
| Type 4 | 20–38 µm | 190 µm | 230 µm | Comfortable on five-ball; at the limit on six-ball |

Source: [[SolderPowderParticleSize]], [[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]]. Type 3 is at or past its limit on both the ball rule and the area ratio.

## 3. Recommendation: do both, move to Type 4 and fix the stencil

**Stay on Type 3? No.** It fails the area ratio, and the ball rule leaves it 5 µm of margin (or none, by the six-ball rule).

**Type 4 only? It helps, but not enough.** Type 4 fixes the powder-size margin, but area ratio is pure geometry, so it stays at 0.575. Finer powder gains less at low area ratios: transfer efficiency ranks T5 > T4 > T3, but the gap narrows as AR falls ([[solder-paste-type-3-vs-type-4-vs-type-5]]). On printing below 0.66, O'Neil concludes: "Achieving similar results in a production environment is possible but not probable" ([[e39-s05-03-timothy-o-neil-pdf]]).

**Change the stencil? Yes, this fixes the actual problem.** Options in order of preference:

| Option | AR | Trade-off |
|---|---|---|
| **0.08 mm (3 mil) stencil**, or a 0.08 mm step-down at the BGA only | 0.23 / 0.32 = **0.72** | Nominal volume drops about 20%. If other parts need the 0.1 mm volume, use a step-down at the BGA instead of thinning the whole foil ([[solder-paste-sierra-circuits]]). |
| **Bigger aperture** at 0.1 mm: d ≥ 4 × 0.66 × 0.10 = **0.264 mm** | 0.66 | Depends on pad and pitch. At 0.4 mm pitch this leaves about 0.136 mm of web between apertures, so bridging risk rises. |
| **Nano-coating** the existing stencil | still 0.575 | Improves release ([[solder-paste-type-3-vs-type-4-vs-type-5]] reports a "dramatic" gain with coating plus T4/T5). Use it as a stopgap; it doesn't change the geometry. |

**Action plan**
1. **Now:** switch to Type 4, and nano-coat the current stencil if that can be done quickly.
2. **Permanent fix:** a 0.08 mm stencil, or a 0.08 mm step-down at the BGA, which brings AR to 0.72.
3. **Verify:** run SPI (solder paste inspection) on the BGA sites before and after, and compare the average transfer efficiency and how much it varies.

**Open questions for the customer:** the BGA pitch and pad diameter (to decide whether the bigger-aperture option is possible); what else is on the board (whole-stencil change vs. step-down); and the defect they actually see. Insufficient paste and open joints point to release. Head-in-pillow or voiding would point toward reflow profile or flux ([[PostReflowDefects]]).

## Caveats

- The claim that the thinner stencil's ~20% nominal volume loss is partly offset by better, more consistent release is engineering judgment. No ingested source gives transfer-efficiency figures at these exact area ratios.
- The 0.4 mm pitch used in the bigger-aperture row is an assumption; the customer has not given the pitch.
