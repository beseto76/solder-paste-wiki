---
title: "Reflow Soldering"
type: concept
tags: [reflow, smt-process, thermal-profile]
sources: [1-s2-0-s2238785425015303-main-pdf, low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb, properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process, the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]
last_updated: 2026-10-24
---

# Reflow Soldering

## Definition
The thermal process step in which deposited/printed solder paste is heated above its melting point to form metallurgical joints between components and a substrate, then cooled to solidify the joint.

## Key Aspects
- Reflow temperature is typically set ~30 °C above the solder's melting point ([[1-s2-0-s2238785425015303-main-pdf]]).
- Low-temperature solder systems (SnBi, SnIn, SnBiIn, SnBiInZnAg) enable reflow as low as ~100 °C, reducing thermal budget for advanced packaging and temperature-sensitive components — but tend to trade off brittleness/creep resistance and are more prone to nanoparticle oxidation during synthesis and processing.
- Reflow duration and temperature directly govern [[IntermetallicCompounds]] growth thickness and morphology at the joint interface.
- **Sn-Bi paste profile (added 2026-10-24)**:
  - Peak is about 165–180 °C, roughly 25–30 °C above the 138 °C melt and 70–80 °C below a SAC305 profile.
  - Too low a peak or too short a time above liquidus gives incomplete reflow and dull, grainy joints ([[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]]).
- **Peak temperature sets Bi mixing into SAC balls**: with Sn-Bi paste on SAC305 balls, mixing rose from about 35% (180 °C) to 55% (195 °C) to 85% (205 °C). Time above 138 °C beyond about 85–90 s added little ([[properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process]]; see [[HybridSolderJoints]]).
- **Ramp rate and resin pastes**: a slow initial ramp (1–2 °C/s) let resin in a joint-reinforced LTS paste gel before the solder wet the ball, causing HoP-like defects. A ramp above 3 °C/s is suggested ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]).

## Connections
- [[SolderPaste]] — reflow is the process step that converts paste into a bonded joint.
- [[IntermetallicCompounds]] — reflow parameters (time, temperature) control IMC growth kinetics.
- [[HybridSolderJoints]] — peak temperature as the Bi-mixing control in SAC-ball/Sn-Bi-paste joints.
- [[LowTemperatureSolder]] — low-temperature alloy context.

## Sources
- [[1-s2-0-s2238785425015303-main-pdf]] — pressureless reflow at 100 °C for SnBiInZnAg nanoparticle paste on Cu.
- [[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]] — Sn-Bi profile numbers.
- [[properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process]] — peak temperature vs. time above melting for Bi mixing.
- [[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]] — ramp rate for resin-reinforced pastes.
