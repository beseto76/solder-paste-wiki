---
title: "Low-Temperature Solder (Sn-Bi Alloys)"
type: concept
tags: [sn-bi, low-temperature, brittleness, alloying, warpage, fpcb, drop-shock, hybrid-joint, lead-contamination]
sources: [1-s2-0-s2238785425015303-main-pdf, crystals-11-00733-pdf, improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in, low-melting-temperature-sn-bi-solder-effect-of-alloying-and-nanoparticle-addition-on-the-microstruct, dispensing-jetprinting-solder-paste-mbo, deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo, sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism, drop-shock-behavior-of-low-temperature-solder-bga, properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process, the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi, low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]
last_updated: 2026-10-24
---

# Low-Temperature Solder (Sn-Bi Alloys)

## Definition
Solders based on the Sn-Bi eutectic (about Sn42Bi58 / Sn-58wt%Bi) melt near 138–139 °C, about 80 °C below SAC305 (217–220 °C). They reflow at a much lower peak temperature, which reduces board and package warpage and protects heat-sensitive parts such as flexible printed circuits. The cost is a brittle bismuth phase.

## Key Aspects
- **Why use them**:
  - Lower thermal budget and less warpage; suits FPCBs and heat-sensitive components ([[low-melting-temperature-sn-bi-solder-effect-of-alloying-and-nanoparticle-addition-on-the-microstruct]]).
  - Typical peak is about 165–180 °C ([[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]]).
  - Reflowing at 160–180 °C cut FCBGA and component warpage by 30–50% (Mokler, cited in [[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]] and [[properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process]]). Warpage drives head-on-pillow, non-wet opens and ball bridging.
  - Enables step soldering, since the second pass doesn't remelt SAC305.
  - Advanced-packaging nanoparticle variants reflow near 100 °C ([[1-s2-0-s2238785425015303-main-pdf]]).
- **Laptops were the first major application**, so most LTS reliability work has focused on drop and mechanical shock ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]).
- **The problem: brittle Bi**:
  - Bi is brittle and segregates and coarsens on heating. Cracks run along Bi-rich grain boundaries or IMC interfaces ([[improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in]], [[crystals-11-00733-pdf]]).
  - Plain 42Sn-58Bi has confirmed "poor mechanical shock resistance" and "lower fatigue life", attributed to its brittle two-phase lamellar microstructure ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]).
  - SAC305 drop-shock performance is cited as about **4×** that of SnBi (secondary citation in [[properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process]]).
  - Sn-Bi is stronger in tension but less ductile, so it absorbs less energy before cracking under drop, shock or bending ([[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]]).
- **Drop/shock is the main weakness; thermal fatigue is manageable with enhanced alloys**:
  - In the iNEMI CTBGA84 study, ductility-enhanced LTS legs (hybrid, homogeneous and resin-reinforced) matched or exceeded SAC305 characteristic life under −15/85 °C and, with one exception, 0/100 °C ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]).
  - In drop testing, Bi-bearing joints still trailed all-SAC ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]]). One LTS alloy had to be drop-tested at a lower pulse than SAC305 ([[drop-shock-behavior-of-low-temperature-solder-bga]]).
- **Joint construction matters as much as alloy**: a SAC-ball BGA soldered with Sn-Bi paste forms a **hybrid** joint, not a Sn-Bi joint. See [[HybridSolderJoints]] for the paste:ball volume ratio (about 0.5), peak-temperature-driven Bi mixing, hot tearing, and the drop ranking all-SAC > homogeneous LTS > hybrid.
- **LTS joints strengthen after reflow**: one LTS alloy's drop life was 33–80% lower right after reflow than after room-temperature aging, and needed about 7 days or more to stabilize ([[drop-shock-behavior-of-low-temperature-solder-bga]]).
- **Mitigation by alloying**:
  - 0.4 wt% Ag refines coarse Bi via Ag₃Sn and raises strength and elongation from a Sn42Bi58 baseline of about 66.2 MPa / 23.0%. Adding In up to about 1.5% helps further, but excess In weakens joints ([[improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in]]).
  - 0.25–1.0 wt% Ag improves ductility ([[properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process]]), but above about 1 wt% Ag the Ag₃Sn phase grows and ductility falls. "A small silver addition helps, but it does not turn Sn-Bi into a rugged alloy" ([[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]]).
  - Proprietary "ductile metallurgies" are what the industry studies use ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]]).
  - Ag/Zn doping cut nanoparticle oxidation by about 20% ([[1-s2-0-s2238785425015303-main-pdf]]).
- **Mitigation by reinforcement**:
  - Epoxy cover layers raised shear strength 1.4–1.6× as soldered and kept an advantage after JEDEC thermal cycling and humidity aging ([[crystals-11-00733-pdf]]; see [[ReliabilityTesting]]).
  - Joint-reinforced pastes (JRP) are one iNEMI construction. Resin that gels before the solder wets can cause HoP-like defects ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]).
- **Lead contamination hazard**:
  - Sn, Bi and Pb form a ternary eutectic at **95.3 ± 0.5 °C** (NIST, linked in [[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]]). This is consistent with Sn18Pb32Bi50 at 98 °C in [[dispensing-jetprinting-solder-paste-mbo]].
  - Leaded paste, leaded HASL finishes, leaded terminations and shared rework tools are all lead sources.
- **Commercial alloys** (solidus/liquidus, °C, from MBO's table): Sn43Bi57 139/eutectic; Sn42Bi57.6Ag0.4 and Sn42Bi57Ag1 139/eutectic; SIA 139/189; Sn18Pb32Bi50 98/eutectic ([[dispensing-jetprinting-solder-paste-mbo]]).
  - Off-eutectic Sn64Bi35Ag1 (~138–176 °C) is "not a drop-in low-temp paste" ([[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]]).
  - Vendor pastes as fine as Type 6 exist; jetting pastes for low-temperature alloys use Type 5 powder.
- **Hybrid drop claims**: the deep-research report's claim that hybrid "Durafuse"-type systems reach SAC305 drop shock remains unverified. Intel's data show hybrid SAC/Sn-Bi joints as the *weakest* drop construction tested.

## Gaps
- The Kang et al. review's body text was not captured (abstract only).
- No source yet on **board-level bend testing** of Sn-Bi joints.
- The Intel drop and thermal-cycle tables were images and not captured, so there are no numeric G-levels or Weibull values.

## Connections
- [[HybridSolderJoints]] — SAC-ball + Sn-Bi-paste joints, mixing, hot tearing, drop ranking.
- [[snbi-laptop-not-drop-in]] — customer case: why Sn42Bi58 isn't a drop-in for a thin laptop board.
- [[SolderPaste]] — nanoparticle and Sn-Bi paste variants.
- [[IntermetallicCompounds]] — IMC growth at Sn-Bi/Cu interfaces.
- [[ReflowSoldering]] — lower peak-temperature profiles; peak sets Bi mixing.
- [[ReliabilityTesting]] — drop, thermal cycling, time-after-reflow effect.
- [[RoHS]] — Sn-Bi is a lead-free alternative to SAC; Bi not restricted.
- [[SolderPasteJetting]] — Type 5 jetting pastes for low-temperature alloys.
- [[iNEMI]], [[Intel]] — main industry research on LTS for computing.

## Sources
See frontmatter.
