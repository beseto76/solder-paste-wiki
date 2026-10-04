---
title: "Stencil Printing"
type: concept
tags: [smt, stencil-printing, process-parameters]
sources: [43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-, e39-s05-03-timothy-o-neil-pdf, ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots, rehology-wetting-characterizations-flux-smta-pdf, solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb, optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s, solder-paste-type-3-vs-type-4-vs-type-5, solder-paste-sierra-circuits]
last_updated: 2026-10-04
---

# Stencil Printing

## Definition
The SMT assembly process step in which solder paste is deposited onto PCB bonding pads by squeegeeing it through a patterned metal stencil placed on the board. Print quality here drives the majority of downstream soldering defects — industry estimates cited by [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]] put 50-70% of soldering defects at the printing stage.

## Key Aspects
- **Process parameters**: printing pressure (higher pressure → less deposition, via "scooping"), squeegee direction (front/rear can differ due to machine-specific mechanical alignment), travel distance before the aperture (insufficient distance leaves paste un-rolled and irregular), and proximity to the board edge (fixture-induced gaps increase deposition near edges).
- **Stencil design parameters**: aperture orientation relative to print direction (0° superior to 45° vector print — sharp corners impede release), aspect ratio (aperture width / stencil thickness) and area ratio (aperture area / aperture wall area) — IPC-7525 recommends aspect ratio > 1.5 and area ratio > 0.66 for reliable paste release; higher ratios give greater, less variable transfer ratio.
- **Transfer ratio**: ratio of stencil feature dimensions (thickness, aperture size/volume) to actual deposited solder paste dimensions — the core metric used to evaluate printing performance.
- First-run effect: the first ~2 boards printed after loading fresh paste show lower/irregular deposition due to air blisters in the paste — test prints are recommended before mass production.

- **Aperture shape**: squares deposit the most volume but the most variability (paste sticks in corners); circles deposit less volume with similar variability; "squircles" (rounded-corner squares) combine higher volume than either with lower variability, especially after long print-pause times ([[e39-s05-03-timothy-o-neil-pdf]]).
- **NSMD vs. SMD pad definition** ([[e39-s05-03-timothy-o-neil-pdf]]):
  - On an **NSMD** (copper-defined) pad, the mask opening is larger than the copper, leaving a ring of bare board around the pad. On an **SMD** (mask-defined) pad, the mask overlaps the copper edge.
  - With the aperture the same size as the pad (**1:1**), the stencil has nothing flat to seal against at an NSMD pad's edge. Paste is pushed out under the stencil into the bare-board ring (**pump-out**), because the seal (**gasketing**) is poor. NSMD pads therefore get **more paste, and the amount varies more** from print to print.
  - On an SMD pad, the stencil seals on the surrounding mask, so paste stays in the aperture: **less paste, more consistent**.
  - A common fix for NSMD is an aperture slightly smaller than the pad, so the stencil seals on the copper ([[solder-paste-sierra-circuits]]).
  - This is a real printing difference, separate from the SPI measurement error that makes SMD pads *read* low ([[SolderPasteInspection]]).
  - The seal-and-trench mechanism is an explanation of the source's "gasketing/pump-out" finding; full plain-language version in [[key-factors-stencil-printing]].
- **Powder mesh size**: see [[SolderPowderParticleSize]] — finer powder (T4→T5) gives a modest transfer-efficiency/consistency benefit at low area ratios, but the gain is marginal in production and comes with cost/supply-chain tradeoffs.

- **Equipment mechanics**: stencils are thin metal (brass, stainless steel, nickel) sheets with laser-cut, chemically-etched, or electroformed apertures, glued to a mesh and stretched onto a frame; thickness (typ. 4-12 mils) sets deposited solder volume and can be "stepped down" (etched thinner) locally for fine-pitch devices. Squeegee blades (polyurethane, polypropylene, stainless steel, or composite) press paste through apertures; too-soft a blade causes "scooping" — it flexes into the aperture and pulls paste back out instead of leveling it ([[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]]).
- **Automatic vs. semi-automatic printers**: automatic printers run a pre-tested board profile (squeegee speed/force, paste dispense timing, cleaning frequency) with SMEMA-standard board transport, vacuum work-holding, vision-system fiducial alignment, and inline 2D/3D print verification; semi-automatic printers require manual parameter entry, manual board alignment (e.g., via a mylar-film carrier technique), and manual paste stirring/spreading with a spatula ([[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]]).
- **Snap-off distance**: the gap (if any) between stencil and board during printing; either the board contacts the stencil directly, or is held a preset "snap-off" distance short of it, with the stencil releasing from the board before the squeegee lifts.
- **Fine-pitch stencil design** (per IPC-7525/7527, via [[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]]): laser-cut or electroformed stencils with nano-coatings improve paste release for fine-pitch apertures; common aperture sizing is 1:1 or a 5-10% reduction relative to pad size, with rounded corners or "home plate" shapes for certain component types to reduce bridging/mid-chip solder balls. Manual syringe dispensing is a lower-consistency alternative for prototypes/very small runs.

- **Stencil technology at ultra-fine apertures** (added 2026-09-19, [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]]): at similar area ratios, 30 µm and 40 µm **laser-cut** stencils outperformed a 35 µm **electroform** stencil (thinnest best; SPC only slightly worse at 40 µm); 60 µm-aperture printing with Type 7 paste was feasible using a 30 µm nano-coated laser-cut stencil. Removing solder mask around pads helps transfer efficiency: even a ~25 µm mask height matters with thin stencils and small apertures. Bridging between 008004 passives was avoided down to 50 µm pad spacing with 100%-of-pad apertures.
- **Transfer efficiency vs. powder and coating** ([[solder-paste-type-3-vs-type-4-vs-type-5]]): over area ratios 0.38–0.80, T5 > T4 > T3 with the gap narrowing at small ratios; fine-grain laser-cut steel plus a NanoSlic Gold coating gave a "dramatic" gain with T4/T5.
- **Design rules of thumb** ([[solder-paste-sierra-circuits]]): aspect ratio = aperture width / stencil thickness; area ratio = pad area / aperture-wall area; too-thick stencils hold paste by surface tension; apertures slightly smaller than pads for gasketing, with special shapes to cut mid-chip solder balls; stainless steel standard, nickel for fine pitch; step-up/step-down stencils for mixed parts; "window" apertures on thermal pads; fiducials 1–3 mm diameter, ≥3 mm from board edge.
- **Limits and alternatives**: stencils struggle with ≤01005 parts, cavities and height steps, and cost per board rises for lot-size-1 work; stencil-free jetting complements printing there — see [[SolderPasteJetting]] and [[the-benefits-of-an-all-in-one-solution-pick-and-place-jet-printer-and-glue-jetter-in-one-machine-for]].

## Connections
- [[SolderPasteJetting]] — stencil-free alternative and hybrid partner.
- [[SolderPaste]] — the material being deposited.
- [[SolderPasteInspection]] — the downstream measurement step that evaluates print quality.
- [[PostReflowDefects]] — defects (shorts, opens, tombstoning) that trace back to printing-stage deposition problems.
- [[SolderPowderParticleSize]] — powder type/mesh size and area-ratio/5-Ball-Rule guidance for aperture design.
- [[PickAndPlace]] — the next step in the SMT assembly sequence (print → place → reflow).
- [[SolderPasteRheology]] — the paste-flow physics (stringing, bridging, viscosity window) underlying printing/release behavior.
- [[IPC]] — IPC-7525/7527 as the governing stencil-design standards.

## Sources
- [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]] — production-data study of printing pressure, squeegee, stencil aperture, and PCB design parameters vs. solder deposition.
- [[e39-s05-03-timothy-o-neil-pdf]] — DOE on powder mesh size (T4/T5/T6), aperture shape, and pad definition effects on transfer efficiency and consistency.
- [[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]] — operator-training walkthrough of stencil/squeegee mechanics and automatic/semi-automatic printer operation.
- [[rehology-wetting-characterizations-flux-smta-pdf]] — paste rheology (stringing/bridging viscosity window, release-speed dependence) underlying print/release behavior.
- [[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]] — fine-pitch stencil design principles (nano-coating, aperture reduction ratios, home-plate shapes).
- [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]] — laser-cut vs. electroform stencils, Type 7 printing at 60–90 µm apertures.
- [[solder-paste-type-3-vs-type-4-vs-type-5]], [[solder-paste-sierra-circuits]] — transfer efficiency vs. area ratio; stencil design guidelines.
