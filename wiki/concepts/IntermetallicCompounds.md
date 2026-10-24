---
title: "Intermetallic Compounds (IMC)"
type: concept
tags: [imc, metallurgy, solder-joint]
sources: [1-s2-0-s2238785425015303-main-pdf, crystals-11-00733-pdf, rehology-wetting-characterizations-flux-smta-pdf]
last_updated: 2026-08-14
---

# Intermetallic Compounds (IMC)

## Definition
Crystalline compounds formed at the interface between molten/reacting solder and a metal substrate (typically Cu), created by interdiffusion of solder and substrate atoms during reflow. IMC formation is required for a metallurgically bonded, reliable solder joint, but excessive or brittle IMC growth can degrade mechanical reliability.

## Key Aspects
- In Sn-based solders reacting with Cu, the dominant IMC is Cu6Sn5 (or Cu6(Sn,In)5 when In is present), which can exist as the high-temperature η phase or the low-temperature η′ phase (space group C2/c, stable below ~186–189 °C).
- IMC morphology varies with grain structure: coarse grains form hexagonal rod-like structures, fine grains form whisker-like structures ([[1-s2-0-s2238785425015303-main-pdf]]).
- Doping elements (Zn, Ag, Ni, etc.) alter IMC growth kinetics and mechanical properties (e.g., hardness) via solid-solution strengthening, though effects depend on solder form factor — bulk solder vs. nanoparticles can respond oppositely to the same dopant ([[1-s2-0-s2238785425015303-main-pdf]] found Zn/Ag did *not* suppress IMC growth in nanoparticle-based joints, contrary to prior bulk-solder literature).
- IMC thickness and morphology directly affect joint mechanical properties: shear strength, fracture path (brittle fracture tends to propagate along IMC/substrate interfaces).
- In eutectic Sn-Bi/Cu joints, the interfacial IMC is a thin Cu6Sn5 layer (no Cu3Sn observed); its growth rate is temperature-dependent (Arrhenius), growing faster under thermal cycling (125 °C dwell) than under 85 °C humidity aging, with Bi-phase segregation accompanying growth ([[crystals-11-00733-pdf]]).

- Absence of IMC is itself a diagnostic: in a Non-Wet Open (NWO) BGA defect, solder paste lifts entirely off the land pad onto the solder ball during reflow, leaving *no* IMC layer on the pad — confirming the joint failed to wet the pad at all, distinct from ordinary insufficient-IMC-growth cases ([[rehology-wetting-characterizations-flux-smta-pdf]]).

## Connections
- [[SolderPaste]] — IMC formation is the bonding mechanism that solder paste reflow relies on.
- [[ReliabilityTesting]] — thermal cycling and humidity aging protocols used to observe IMC growth kinetics over time.
- [[WettingBehavior]] — successful wetting is the precondition for IMC formation; NWO defects show wetting failure via absent IMC.

## Sources
- [[1-s2-0-s2238785425015303-main-pdf]] — η′-Cu6(Sn,In)5 growth kinetics, morphology, and hardness in a low-temperature SnBiInZnAg nanoparticle solder joint.
- [[crystals-11-00733-pdf]] — Cu6Sn5 growth at Sn-Bi/Cu interface under thermal cycling vs. humidity aging.
- [[rehology-wetting-characterizations-flux-smta-pdf]] — absence of pad-side IMC as a diagnostic marker for Non-Wet Open defects.
