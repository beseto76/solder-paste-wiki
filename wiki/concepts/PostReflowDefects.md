---
title: "Post-Reflow Defects"
type: concept
tags: [defects, tombstoning, solder-shorts, solder-opens, aoi]
sources: [43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-, ipc-smt-pick-and-place-process-and-troubleshooting, rehology-wetting-characterizations-flux-smta-pdf, solder-paste-wikipedia, solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb, troubleshooting-reflow-soldering-defects-a-practical-guide-for-engineers-allpcb, solder-paste-inspection-spi-a-complete-guide-to-process-control-in-smt-assembly, solder-paste-type-3-vs-type-4-vs-type-5, how-to-select-solder-paste-flux-pcbcart, solder-paste-sierra-circuits, optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s, j8-no-clean-jetting-solder-paste, indium-corporations-new-type-6-jetting-solder-paste-hits-market, sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism, the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]
last_updated: 2026-12-12
---

# Post-Reflow Defects

## Definition
Defects observed (typically via automatic optical inspection, AOI) after the reflow soldering step, as opposed to defects caught earlier at solder paste inspection (SPI). Common types: missing components, misaligned components, solder opens, solder shorts, and tombstoning.

## Key Aspects
- **Tombstoning**: one electrode of a passive component lifts off its pad because solder volume on the two pads of the component differs too much, and surface-tension pull on one side isn't counteracted by the other. In [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]], tombstoning correlated with the *difference* in solder volume between a component's two pads (e.g., ≥0.0102 mm³ difference for a 0603 chip resistor), not with the absolute volume on either pad. That rests on only ten tombstoned parts in total, so it is an observation, not an SPI limit.
- **Solder opens**: insufficient solder causes a non-connection. In the cited study, defective pads did *not* show measurably lower solder volume than good pads — the paper attributes opens instead to poor component-electrode solderability or inadequate lead coplanarity, not a printing/volume problem.
- **Solder shorts (bridging)**: caused by excessive solder volume deposition and/or increased solder spread area from low paste viscosity (slumping). This was the dominant defect (70% of all defects) in the cited production dataset, and correlated well with SPI-measured solder area/volume — more likely with fine-pitch components (e.g., 0.4 mm pitch QFP vs. 0.5 mm pitch).
- Industry-wide estimate: ~50-70% of all soldering defects originate at the printing stage rather than at placement or reflow itself. [[solder-paste-wikipedia]] (50-90%) and [[solder-paste-inspection-spi-a-complete-guide-to-process-control-in-smt-assembly]] (>60%) give similar figures. All are informal industry estimates that may repeat one another, not independent measurements *(reworded 2026-12-12)*.

- Not all post-reflow defect root causes trace to printing: placement-stage errors (misaligned components, non-coplanar/skewed leads) from [[PickAndPlace]] are also upstream contributors, independent of solder-volume/printing issues.
- **BGA-specific defects** (distinct from the passive-component defects above): **Head-and-Pillow (HnP)** — package/socket warpage during reflow delays contact between edge/corner solder balls and the paste until center balls have already collapsed, leaving insufficient time for oxide removal at the edges and producing poor, non-coalesced joints there. **Non-Wet Open (NWO)** — concentrated at package corners; warpage plus preferential adhesion of paste to the solder ball (rather than the land pad) causes the paste to lift entirely off the pad during reflow, leaving no IMC on the pad. Both are explained by [[WettingBehavior]] failure modes and were diagnosed/predicted via solder-wetting-balance testing in [[rehology-wetting-characterizations-flux-smta-pdf]]. [[solder-paste-wikipedia]] documents the same failure mode under the name **Head-in-Pillow (HiP)** — increased in frequency since the industry-wide transition to lead-free soldering, and often missed during visual inspection.
- **Solder balling**: small spherical solder beads forming on the PCB surface or near joints (distinct from bridging/shorts); can themselves cause shorts if they migrate during operation. Named as one of the three focal defects (with bridging and tombstoning) in [[troubleshooting-reflow-soldering-defects-a-practical-guide-for-engineers-allpcb]], though that source's underlying cause/solution detail was not recoverable from the raw scrape.
- **Graping and random solder balling (added 2026-09-19)**: "graping" is incomplete coalescence of powder particles during reflow. [[solder-paste-type-3-vs-type-4-vs-type-5]] attributes more random balling and graping in Type 4/5 pastes to higher oxidation potential of finer powder (T4 ≈ +20%, T5 ≈ +75% surface area vs. T3), mitigated by reformulation; [[how-to-select-solder-paste-flux-pcbcart]] adds that flux burning out early at SAC305's 240–250 °C peaks causes poor wetting and graping, and that moisture-laden (hygroscopic) flux causes spattering and solder balls; [[indium-corporations-new-type-6-jetting-solder-paste-hits-market]] claims an oxidation barrier eliminates graping. **Mid-chip solder balls** are countered by special apertures that deposit less paste on the inner edge of chip components ([[solder-paste-sierra-circuits]]). This partly fills the solder-balling detail gap noted below.
- **Bridging and fine-pitch passives**: no 008004 component-to-component bridging was seen down to 50 µm pad spacing with a slump-resistant Type 7 paste at 100%-of-pad apertures ([[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]]); insufficient print deposit was the common failure mode at SiP scale.
- **Hot tearing (low-temperature hybrid BGA joints, added 2026-10-24)**: as the package returns to its room-temperature shape, dynamic warpage strains joints that are not yet fully solid, leaving a crack-like tear. It is worse in hybrid SAC-ball/Sn-Bi-paste joints because the unmelted SAC ball prevents full collapse. Fully melted homogeneous LTS joints avoided it ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]], [[HybridSolderJoints]]).
- **HoP-like defects from resin-reinforced LTS paste**: in an iNEMI JRP leg, resin gelled before the solder melted and wet the SAC sphere, giving time-zero Head-on-Pillow-like joints and failures from 507 thermal cycles. A faster initial ramp (>3 °C/s) is the suggested fix ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]).
- **Voiding**: a jetting paste is reported to reach <5% voiding on BGA and <10% on bottom-terminated ground pads (vendor claim, [[j8-no-clean-jetting-solder-paste]]).
- **Fine-pitch-specific framing**: [[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]] reiterates bridging (excess paste / tight aperture spacing) and tombstoning (uneven reflow heating or pad-design asymmetry) as the dominant fine-pitch defect modes, consistent with the production-data causal picture above.

## Connections
- [[defects-by-process-root-causes]] — paste vs. non-paste causes of each defect, by process stage.
- [[StencilPrinting]] — root-cause process stage for many of these defects.
- [[SolderPasteInspection]] — the measurement stage intended to predict/prevent these defects before reflow.
- [[PickAndPlace]] — an alternative upstream root cause (placement misalignment/lead defects) for defects observed post-reflow.
- [[WettingBehavior]] — explains the mechanism behind BGA-specific HnP and NWO defects.
- [[bga-corner-hip-vs-nwo]] — case: telling corner HiP from NWO in cross-sections, and what to ask the customer.
- [[SolderPowderParticleSize]] — fine-pitch particle-type selection as a lever for reducing bridging risk.
- [[0201-tombstoning-diagnosis]] — tombstoning as volume imbalance *and* heating imbalance (copper, oven orientation); signed pad-to-pad SPI metric; untangling a confounded paste/powder/stencil change.
- [[cold-paste-condensation-solder-balling]] — random solder balling and graping from opening refrigerated paste cold; why Type 4 is worse.
- [[HybridSolderJoints]] — hot tearing in hybrid SAC/Sn-Bi BGA joints.
- [[qfp-bridging-shift-drift]] — fine-pitch bridging that worsens over a shift: clean SPI points to working-life slump, not printing.

## Sources
- [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]] — empirical correlation study between SPI-measured deposition and tombstoning/opens/shorts across ~23,000 PCBs.
- [[ipc-smt-pick-and-place-process-and-troubleshooting]] — placement-stage error modes (misalignment, lead coplanarity/skew) that can precede/compound post-reflow defects.
- [[rehology-wetting-characterizations-flux-smta-pdf]] — Head-and-Pillow and Non-Wet Open BGA defects, diagnosed via solder wetting-balance testing.
- [[solder-paste-wikipedia]] — Head-in-Pillow defect naming and the 50-90%-of-defects-from-printing estimate.
- [[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]] — fine-pitch-specific bridging/tombstoning causes.
- [[troubleshooting-reflow-soldering-defects-a-practical-guide-for-engineers-allpcb]] — names solder balling alongside bridging/tombstoning as a focal defect (detail largely lost to scrape truncation).
- [[solder-paste-inspection-spi-a-complete-guide-to-process-control-in-smt-assembly]] — corroborating ">60% of defects from printing" estimate.
