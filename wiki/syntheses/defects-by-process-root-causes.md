---
title: "Major Defects by Process Stage and Their Solder-Paste Root Causes"
type: synthesis
tags: [defects, root-cause, stencil-printing, spi, pick-and-place, reflow]
sources: [43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-, e39-s05-03-timothy-o-neil-pdf, rehology-wetting-characterizations-flux-smta-pdf, ipc-smt-pick-and-place-process-and-troubleshooting, differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing, solder-paste-wikipedia, solder-paste-inspection-spi-a-complete-guide-to-process-control-in-smt-assembly, solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb, troubleshooting-reflow-soldering-defects-a-practical-guide-for-engineers-allpcb]
last_updated: 2026-10-04
---

# Major Defects by Process Stage and Their Solder-Paste Root Causes

**Question answered:** What are the major defects per each process and their root causes coming from solder paste?

Four process stages are covered in the wiki — **stencil printing → SPI → pick-and-place → reflow** — and most defects with a *paste-material* root cause originate in the first and last of these, with SPI acting as a detection gate rather than a defect source, and pick-and-place contributing defects that are largely *independent* of paste.

## 1. Stencil Printing — where most paste-related defects are created

Industry estimates converge on **50–70% of all SMT defects originating at the printing stage** (corroborated across three independent sources: ~50-70% in [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]], 50-90% in [[solder-paste-wikipedia]], >60% in [[solder-paste-inspection-spi-a-complete-guide-to-process-control-in-smt-assembly]]) — see [[PostReflowDefects]] and [[StencilPrinting]].

| Defect (created here, seen later) | Root cause | Paste-material contribution |
|---|---|---|
| **Bridging / solder shorts** | Excess solder volume or excess spread area | **Low-viscosity/over-thin paste** (slumping) is a direct rheological root cause — [[SolderPasteRheology]]'s "low shear-rate viscosity too low → over-spread and bridging" window. Also driven by squeegee pressure, aperture shape (squares stick/bleed in corners), NSMD pad gasketing effects, and fine pitch (<0.5mm) — [[StencilPrinting]]. Was the **dominant defect (70% of all defects)** in the production dataset in [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]], and correlated well with SPI-measured volume/area. |
| **Stringing** | Paste strands stretch during squeegee/stencil release, can pull solder spheres off the deposit | Root cause is **excessive low-shear-rate viscosity or a too-high stencil release speed** — directly a paste rheology property ([[SolderPasteRheology]]): "Too high [low-shear viscosity] will cause stringing" ([[rehology-wetting-characterizations-flux-smta-pdf]]). Confirmed via extensional (capillary-breakup) rheometry: long break-times at a 10 mm/s pull speed matched observed stringing, and dropping to 1 mm/s cut both. *(Corrected 2026-10-04: this cell previously said high-shear-rate viscosity, which contradicted the source.)* |
| **Insufficient solder / solder opens** | Under-deposition of paste | Partly paste-driven (aperture clogging from **irregular/oversized particle size** relative to aperture — the "5-Ball Rule" in [[SolderPowderParticleSize]]; paste **oxidation/aging thickening** reducing flow) but notably, [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]] found defective pads did **not** show measurably lower solder volume than good pads in their dataset — attributing opens instead to component-lead solderability/coplanarity, **not** a paste-printing volume problem. A genuine case where paste is *not* the root cause despite superficial appearance. |
| **First-run irregularity** | Air blisters in freshly loaded paste | Purely a paste-handling artifact — first ~2 boards after loading show irregular deposition; test prints recommended ([[StencilPrinting]]). |
| **Print-volume variability after pause (RTP)** | Paste's Response-to-Pause property | A named paste rheological property — large volume variation after a print pause is itself a paste-quality signature, not just a process-timing issue ([[SolderPasteRheology]]). |
| **Aperture clogging** | Irregular/oversized solder particles relative to aperture size | Direct paste-material root cause — particle-size mismatch to stencil design; finer types (4/5) need matched apertures ([[SolderPowderParticleSize]], [[solder-paste-type-3-vs-type-4-vs-type-5-pcbcart]]). |

## 2. Solder Paste Inspection (SPI) — a detection gate, not a defect source

SPI itself creates no physical defects, but has a documented **measurement artifact**: on solder-mask-defined (SMD) pads, the SPI algorithm systematically underestimates paste thickness by ~0.01mm relative to non-SMD (NSMD) pads, because it misidentifies mask height as pad height ([[SolderPasteInspection]]). This is separate from — and compounds with — a *real* gasketing/pump-out effect where NSMD pads genuinely deposit more, more-variable paste at 1:1 aperture ratios ([[e39-s05-03-timothy-o-neil-pdf]]). Both push measured/actual volume the same direction and must not be conflated when diagnosing a line.

## 3. Pick-and-Place — defects here are largely *not* paste-caused

Per [[PickAndPlace]], the dominant failure mode is **incorrect feeder loading** (wrong part in wrong feeder location) — cited as the single biggest source of placement errors even among experienced operators, plus feeder-advance miscalibration, unreadable fiducials, and lead coplanarity/skew. **None of these trace to the solder paste itself** — they're upstream contributors to post-reflow defects (misaligned/shifted components, opens from non-coplanar leads) that are independent of paste volume or rheology ([[PostReflowDefects]]).

## 4. Reflow — where paste's material properties surface as finished-joint defects

| Defect | Root cause | Paste-material link |
|---|---|---|
| **Tombstoning** | One component electrode lifts because solder volume differs too much between its two pads (surface-tension pull imbalance) | Correlates with **volume difference** between pads (e.g. ≥0.0102mm³ for a 0603 resistor) — a printing/paste-deposition-stage root cause carried through to reflow ([[PostReflowDefects]], [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]]). Fine-pitch sources also attribute it to uneven reflow heating across pads ([[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]]). |
| **Head-and-Pillow / Head-in-Pillow (HnP/HiP)** — BGA-specific | Package/socket warpage delays edge/corner ball contact with paste until center balls have collapsed; by then paste's **oxide-removal capacity has degraded** | Directly a paste-aging/wettability root cause — a 20s paste pre-heat delay dropped wetting force ~10% and increased wetting time 50%, far more than ball-side reflow aging (~6% force drop over 2 cycles) ([[WettingBehavior]]). Increased in frequency since the lead-free transition ([[solder-paste-wikipedia]]). |
| **Non-Wet Open (NWO)** — BGA-specific, corner-localized | Paste **preferentially adheres to the solder ball over the land pad**, lifting entirely off the pad during reflow — no IMC forms | A paste/ball surface-interaction root cause; counterintuitively *fixed* by deliberately increasing solder-ball oxide (pre-bake), which reduces paste's preferential pull toward the ball (0% vs. 10% baseline defect rate) ([[WettingBehavior]], [[IntermetallicCompounds]]). |
| **Solder balling** | Small spherical beads form on the board surface/near joints | Named as a focal defect in [[troubleshooting-reflow-soldering-defects-a-practical-guide-for-engineers-allpcb]] and [[solder-paste-wikipedia]] (explosive flux-volatile expansion during too-fast a temperature ramp is the classic paste-side cause per Wikipedia's reflow-profile guidance), though this wiki's ALLPCB source lost its detailed cause/solution list to scrape truncation — a documented gap. |
| **Brittle/cracked joints under thermal cycling** | Thick, brittle intermetallic compound (IMC) layers, more pronounced in lead-free (SAC) alloys | A paste **alloy-composition** root cause: lead-free joints show 25-35% greater initial strength but 15-30% higher failure rate after cycling, from thicker/more brittle IMC and grain coarsening under rework ([[differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing]], [[IntermetallicCompounds]], [[ReliabilityTesting]]). |

## Cross-cutting paste-material root causes (not tied to one stage)

- **Rheology** (viscosity, thixotropy, slump) — the mechanistic link behind stringing↔bridging risk window; degrades with paste age/storage temperature ([[SolderPasteRheology]]).
- **Particle size mismatch** — clogging, bridging, or insufficient volume if powder type isn't matched to aperture/pitch ([[SolderPowderParticleSize]]).
- **Storage/handling failures** — temperature excursions in transit, improper conditioning, re-refrigeration of opened containers, or exceeding pot/stencil life all degrade paste before it ever reaches the stencil ([[StorageHandling]]).
- **Flux chemistry mismatch** — no-clean flux on poorly-clean pads risks reliability issues on micro pads (<0.3mm); water-soluble flux left uncleaned risks corrosion ([[FluxChemistry]]).
- **Alloy choice (lead-free vs. leaded)** — higher reflow temperature requirements, higher surface tension/poorer wettability, and IMC brittleness trade-offs ripple through to nearly every downstream defect category above ([[differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing]], [[RoHS]]).

## Sources
- [[PostReflowDefects]]
- [[StencilPrinting]]
- [[SolderPasteInspection]]
- [[SolderPasteRheology]]
- [[WettingBehavior]]
- [[SolderPowderParticleSize]]
- [[IntermetallicCompounds]]
- [[PickAndPlace]]
- [[SolderPaste]]
- [[StorageHandling]]
- [[FluxChemistry]]
- [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]]
- [[e39-s05-03-timothy-o-neil-pdf]]
- [[differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing]]
- [[solder-paste-wikipedia]]
- [[solder-paste-inspection-spi-a-complete-guide-to-process-control-in-smt-assembly]]
- [[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]]
- [[troubleshooting-reflow-soldering-defects-a-practical-guide-for-engineers-allpcb]]
