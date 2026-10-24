---
title: "Hybrid vs. Homogeneous Low-Temperature Solder Joints"
type: concept
tags: [sn-bi, low-temperature, hybrid-joint, homogeneous-joint, bga, bi-mixing, hot-tearing, drop-shock]
sources: [sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism, properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process, the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]
last_updated: 2026-10-24
---

# Hybrid vs. Homogeneous Low-Temperature Solder Joints

## Definition
When a BGA is soldered with a Sn-Bi low-temperature paste at a peak of about 165–205 °C, the result depends on the ball alloy:
- **Hybrid (heterogeneous) joint**: a **SAC** ball, which melts at about 217 °C, does not melt. Bi from the paste mixes only part way up the ball, leaving an unmelted SAC region at the package side over a Bi-rich region at the PCB side.
- **Homogeneous joint**: a **Sn-Bi** ball matched to the paste melts fully, and Bi is distributed through the whole joint.
- **JRP hybrid**: a hybrid joint made with a resin "joint reinforced paste" that forms supporting fillets in situ.

([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]], [[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]])

Switching an existing SAC-ball product to Sn-Bi paste therefore produces **hybrid** joints by default. That is the main reason the change is not a drop-in.

## Key Aspects
- **Bi mixing is set by volume and peak temperature, not time.** Mixing into an 18 mil SAC305 ball was about 35% at 180 °C, 55% at 195 °C and 85% at 205 °C peak. Extending time above 138 °C from about 85 s to 240 s added little and made paste wet over the top of the ball ([[properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process]]).
- **Paste:ball volume ratio about 0.5 is the documented optimum** ([[Intel]]). Too little paste gives PCB-side cracks. Too much puts Bi at the package interface, where 5–12 wt% Bi sharply cuts elongation and causes brittle package-side failures ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]]).
- **Mixing window by analogy**: SnPb/SAC backward-compatibility work suggested more than 30% mixing to avoid hot tearing and less than 80% to avoid brittle package-side rupture. Applying this to SnBi/SAC is by analogy, not measured ([[properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process]]).
- **Two mixing mechanisms**: (1) Bi diffuses up through the center of the ball; (2) paste wets around the unmelted ball. Mechanism 2 limits center diffusion and can leave Bi at the top of the joint.
- **Hot tearing**: the unmelted SAC core acts as a standoff, so the joint does not collapse fully. Package warpage as it cools then tears joints that are not yet fully solid. Fully melted homogeneous joints did not hot-tear ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]]).
- **Drop shock** (0.43 mm BGA, 700 µm board, no corner adhesive): ranked all-SAC > homogeneous LTS (close to all-SAC for critical pins) > hybrid with optimized mixing > hybrid with excess mixing. Hybrid joints cracked at the solder/PCB-pad interface, and all-SAC by pad cratering ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]]).
- **Thermal cycling** (enhanced alloys):
  - Homogeneous joints had a tighter, more predictable failure distribution than hybrids, because hybrid crack location varies.
  - In the iNEMI CTBGA84 study, hybrid, homogeneous and JRP legs mostly matched or exceeded SAC305 characteristic life.
  - Exceptions: one hybrid leg at 0/100 °C, and early HoP-like failures in one JRP leg from premature resin gelling ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]).

## Practical implications
- Converting a SAC-ball BGA product to Sn-Bi paste requires designing the **paste:ball volume ratio** with the stencil, setting **peak temperature** for the mixing target, and **re-qualifying drop and bend**.
- A homogeneous joint requires Sn-Bi-balled components, which changes the component supply chain.
- These are the sourced basis for the "not a drop-in" argument in [[LowTemperatureSolder]].

## Connections
- [[LowTemperatureSolder]] — alloy-level context.
- [[ReflowSoldering]] — peak temperature as the mixing control.
- [[StencilPrinting]] — aperture and stencil thickness set the paste:ball volume ratio.
- [[PostReflowDefects]] — hot tearing; HoP-like JRP defects.
- [[ReliabilityTesting]] — drop and thermal-cycling methods.
- [[snbi-laptop-not-drop-in]] — applies this to a laptop SAC→SnBi switch.

## Sources
See frontmatter.
