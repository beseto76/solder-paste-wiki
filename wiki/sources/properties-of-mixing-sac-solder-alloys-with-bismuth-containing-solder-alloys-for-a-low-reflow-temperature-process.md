---
title: "Properties of Mixing SAC Solder Alloys with Bismuth-Containing Solder Alloys for a Low Reflow Temperature Process (RIT)"
type: source
tags: [sn-bi, low-temperature, hybrid-joint, bi-mixing, reflow-profile, bga]
date: 2023-01-01
source_file: raw/properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process.md
---

## Summary
Swanson (Digital Instruments) and Anselm (Rochester Institute of Technology), *SMTA Journal* (2023 issue; based on a 2020 RIT MSc thesis), measure how far Bi from a low-temperature paste mixes into an 18 mil SAC305 ball. They test three pastes (Sn42Bi58; Sn42Bi57Ag1; a proprietary 40–58% Bi micro-alloy), peaks of 180, 195 and 205 °C, and 120 or 240 s time above 138 °C (TAM). **Peak temperature drives mixing; extra time above melting barely helps.** The authors conclude mixing must be controlled through paste and ball volumes. The test used hand-placed loose balls, not real BGA components. The issue month was not captured, so the date above is approximate.

## Key Claims
- **Mixing vs. peak** (all pastes, approximate from the summary plot): about **35% at 180 °C, about 55% at 195 °C, about 85% at 205 °C**. At 195 °C the three pastes did not differ significantly.
- **Time above melting has limited effect**: 85–90 s gives statistically similar mixing to 120 or 240 s. Long TAM made paste wet *up and over* the ball, putting Bi at the top of the joint and risking "two brittle interface[s]" at top and bottom.
- **Mixing range from the SnPb backward-compatibility literature**: more than 30% mixing was needed to avoid hot tearing at the PCB land, and less than 80% to avoid brittle rupture at the package interface.
- **Two mixing mechanisms** (from Intel/RIT 2017 work): (1) center diffusion of Bi up through the ball, driven by the Bi concentration gradient and ball alloy; (2) paste wetting around the unmelted ball, which limits center diffusion.
- **Calculated mixed composition** for Sn42Bi58 paste on SAC305 at a 0.21:1 paste:ball volume ratio: about 85.9% Sn, 11.3% Bi, 2.4% Ag, 0.4% Cu.
- **Literature cited**: eutectic SnBi was set aside as a SnPb replacement because of "poor mechanical shock and fatigue resistance". SAC305 drop-shock performance is cited as about **4×** that of SnBi (secondary citation of Ribas et al., 2014). Adding 0.25–1.0 wt% Ag improves ductility, and Sn42Bi57.6Ag0.4 is the preferred commercial alloy.
- **Warpage**: a common component's warpage dropped 30–50% at 160–180 °C peaks (citing Mokler et al., 2016).

## Key Quotes
> "This experiment effectively demonstrates that the reflow profile parameter for time above melting has limited effectiveness in additionally mixing the paste with the BGA solder ball. Optimization of mixing percentages will need to be achieved by optimizing the paste and ball volumes." — abstract and summary

## Connections
- [[HybridSolderJoints]] — Bi-mixing mechanisms and the mixing-percentage window.
- [[LowTemperatureSolder]] — Ag microalloying and the shock-resistance limitation.
- [[ReflowSoldering]] — peak temperature, not time above liquidus, as the mixing control.
- [[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]] — reaches the same conclusion: control mixing with the paste:ball volume ratio.
- [[improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in]] — Ag microalloying consistent with this source's literature review.

## Contradictions
- None with wiki sources. The ">30% / <80% mixing" window comes from SnPb/SAC backward-compatibility work and is applied to SnBi/SAC here by analogy, not measured directly.
