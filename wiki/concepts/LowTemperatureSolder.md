---
title: "Low-Temperature Solder (Sn-Bi Alloys)"
type: concept
tags: [sn-bi, low-temperature, brittleness, alloying, warpage, fpcb]
sources: [1-s2-0-s2238785425015303-main-pdf, crystals-11-00733-pdf, improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in, low-melting-temperature-sn-bi-solder-effect-of-alloying-and-nanoparticle-addition-on-the-microstruct, dispensing-jetprinting-solder-paste-mbo, deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]
last_updated: 2026-09-19
---

# Low-Temperature Solder (Sn-Bi Alloys)

## Definition
Solders based on the Sn-Bi eutectic (about Sn42Bi58 / Sn-58wt%Bi) that melt near 138–139 °C, roughly 80 °C below SAC305 (217–220 °C). They allow reflow with much lower peak temperature, reducing board/package warpage and protecting heat-sensitive parts such as flexible printed circuits, at the cost of a brittle bismuth phase.

## Key Aspects
- **Why use them**: lower thermal budget and warpage, FPCB and heat-sensitive components ([[low-melting-temperature-sn-bi-solder-effect-of-alloying-and-nanoparticle-addition-on-the-microstruct]]); advanced-packaging variants reflow near 100 °C ([[1-s2-0-s2238785425015303-main-pdf]]). The uncited deep-research report gives ~165–175 °C peak vs. 240–250 °C for SAC305.
- **The problem**: Bi is brittle and segregates and coarsens during heating; cracks propagate along Bi-rich grain boundaries or IMC interfaces under shock or bending ([[improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in]]).
- **Mitigation by alloying**: 0.4 wt% Ag refines coarse Bi (via Ag₃Sn) and raises strength and elongation from a Sn42Bi58 baseline of ~66.2 MPa / 23.0%; adding In (up to ~1.5%) further helps by dissolving in and softening the Sn matrix, but excess In weakens joints. Ag/Zn doping in nanoparticles reduced oxidation ~20% ([[1-s2-0-s2238785425015303-main-pdf]]).
- **Mitigation by reinforcement**: epoxy cover layers raised shear strength 1.4–1.6× as-soldered and retained an advantage after JEDEC thermal cycling and humidity aging ([[crystals-11-00733-pdf]]; see [[ReliabilityTesting]]).
- **Commercial alloys** (melting points from MBO's table, °C solidus/liquidus): Sn43Bi57 139/eutectic; Sn42Bi57.6Ag0.4 and Sn42Bi57Ag1 139/eutectic; SIA 139/189; Sn18Pb32Bi50 98/eutectic ([[dispensing-jetprinting-solder-paste-mbo]]). Vendor pastes as fine as Type 6 exist; jetting pastes for low-temperature alloys use Type 5 powder.
- **Hybrid systems** (mixed low-temperature and SAC solder for drop-shock resilience) are mentioned only in the deep-research report and are unverified.

## Gaps
- The Kang et al. review's body text was not captured (abstract only); its quantitative survey of alloying/nanoparticle effects is therefore missing from the wiki.

## Connections
- [[SolderPaste]] — nanoparticle and Sn-Bi paste variants.
- [[IntermetallicCompounds]] — IMC growth at Sn-Bi/Cu interfaces.
- [[ReflowSoldering]] — lower peak temperature profiles.
- [[RoHS]] — Sn-Bi is a lead-free alternative to SAC.
- [[SolderPasteJetting]] — Type 5 jetting pastes for low-temperature alloys.

## Sources
See frontmatter.
