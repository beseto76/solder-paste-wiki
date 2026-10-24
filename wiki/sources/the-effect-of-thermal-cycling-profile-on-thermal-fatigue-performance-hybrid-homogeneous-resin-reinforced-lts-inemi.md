---
title: "The Effect of Thermal Cycling Profile on Thermal Fatigue Performance of an 84-Pin Thin Core BGA with Hybrid, Homogeneous, and Resin Reinforced Low Temperature Solder Interconnects (iNEMI LTSPR)"
type: source
tags: [sn-bi, low-temperature, thermal-cycling, hybrid-joint, homogeneous-joint, resin-reinforced, inemi, bga]
date: 2023-10-09
source_file: raw/the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi.md
---

## Summary
An interim report from the [[iNEMI]] BiSn-based Low Temperature Soldering Process and Reliability (LTSPR) project, Phase 3 (Burkholder, Aspandiar et al., [[Intel]], Nokia, Dell, HP, Indium, MacDermid Alpha, Senju and others; SMTA International 2023). It thermal-cycles an 84-pin thin-core BGA (CTBGA84) with seven legs:
- **homogeneous** LTS joints
- **hybrid** joints: SAC ball with a ductile-metallurgy LTS paste
- **JRP hybrid** joints: hybrid joints made with a resin "joint reinforced paste"
- a **SAC305 baseline**

Two profiles were used: 0/100 °C (IPC-9701B TC1) and −15/85 °C. The second was chosen so Bi-Sn and SAC run at more comparable homologous temperatures. Headline result: **all enhanced LTS legs matched or beat SAC305 characteristic life at −15/85 °C**, and all but one did at 0/100 °C. Two −15/85 °C legs had not reached failure criteria when the paper was written.

## Key Claims
- **Background**: plain 42Sn-58Bi has confirmed "poor mechanical shock resistance" and "lower fatigue life", attributed to its "brittle two-phase lamellar microstructure". Suppliers responded with **ductile metallurgies** (alloy modifications) and **JRP** pastes (resin that forms in-situ fillets during reflow).
- **Laptops came first**: "The initial applications for low temperature solder have been in portable consumer electronics such as laptop computers", so most hybrid reliability testing has focused on **mechanical shock and drop**. Thermal-cycling data are much scarcer.
- **Warpage motivation**: reflow at 160–180 °C could minimize component warpage, with a 30–50% FCBGA warpage reduction below 180 °C (citing Mokler). Warpage causes head-on-pillow, non-wet open and solder ball bridging.
- **Profile choice**: 100 °C is close to LTS melting onset and most consumer computers don't run continuously at 100 °C, hence the second −15/85 °C profile. Phase 3b plans to test an upper dwell above 0.95 homologous temperature for SnBi.
- **Characteristic life**: at −15/85 °C all LTS legs were comparable to or exceeded SAC305 (90% confidence intervals). At 0/100 °C the same held except hybrid "Red Flesh", which was lower.
- **Early failures**: at −15/85 °C, hybrid "Golden Pillow 2" JRP had first failures from 507 cycles (β = 1.1), traced to a time-zero **HoP-like defect**. The cause was resin gelling before the solder melted and wet the SAC sphere. A ramp rate above 3 °C/s (instead of 1–2) is suggested as the fix. At 0/100 °C, homogeneous Red Flesh had worse 1% cumulative failure.
- **Failure modes**: mostly fatigue cracking in bulk solder near the package side, in the SAC region of hybrids. Some hybrids showed mixed interfacial/fatigue failures, possibly from Bi diffusing into and strengthening the SAC region during cycling. Cracks in the Bi-mixed region ran along phase boundaries and recrystallized Sn grains, and occasionally by cleavage through Bi precipitates.

## Key Quotes
> "independent investigations confirmed the poor mechanical shock resistance [16] and lower fatigue life [14] of 42Sn-58Bi, which was attributed to its brittle two-phase lamellar microstructure." — introduction

> "The initial applications for low temperature solder have been in portable consumer electronics such as laptop computers [21], thus most of the hybrid reliability testing has been focused on mechanical shock and drop requirements" — introduction

## Connections
- [[LowTemperatureSolder]] — thermal-cycling performance of enhanced LTS vs. SAC305.
- [[HybridSolderJoints]] — hybrid, homogeneous and JRP joint constructions and their failure modes.
- [[ReliabilityTesting]] — IPC-9701B TC1 and homologous-temperature-matched profile selection.
- [[PostReflowDefects]] — HoP-like defect from premature resin gelling in JRP pastes.
- [[iNEMI]], [[Intel]] — project and lead authors.
- [[crystals-11-00733-pdf]] — an earlier resin-reinforced Sn-Bi study at coupon level.
- [[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]] — Intel's hybrid vs. homogeneous comparison.

## Contradictions
- None outright, but it adds a nuance: the wiki previously framed Sn-Bi as fatigue-limited (based on plain Sn-58Bi in [[crystals-11-00733-pdf]]). For **enhanced** LTS alloys, thermal fatigue at consumer-computer profiles was comparable to SAC305. **Drop/shock, not thermal cycling, remains the principal Bi weakness.**
- Interim results: two legs had not reached N63 failure.
