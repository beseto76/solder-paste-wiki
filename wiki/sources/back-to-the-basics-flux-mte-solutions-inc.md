---
title: "Back to the Basics: Flux (MTE Solutions)"
type: source
tags: [flux, no-clean, water-soluble, j-std-004, copper-mirror]
date: 2025-02-20
source_file: raw/back-to-the-basics-flux-mte-solutions-inc.md
---

## Summary
A distributor blog post (MTE Solutions, technical content credited to Indium Corporation) explaining what flux does, comparing no-clean and water-soluble flux, and decoding the J-STD-004 four-character code. It is the clearest single explanation of the code in the wiki, with a simplified activity definition based on the copper-mirror test.

## Key Claims
- Flux removes oxide layers when heated so solder can wet; without it, oxidized surfaces give cold, insufficient or no joints.
- **No-clean**: rosin/resin-based, lower activity, residue left in place because the rosin/resin encapsulates leftover activator and renders it inert. **Water-soluble**: organic-acid based, no rosin/resin, higher activity, residue conductive/corrosive and must be fully removed with deionized water.
- **Partial-cleaning rule**: never partially clean no-clean residue; a partial clean with an incompatible solvent can break the encapsulant without removing the activator, exposing active chemistry (corrosion, leakage currents). Partially cleaned water-soluble residue also causes leakage and corrosion.
- **J-STD-004 code** = composition (RO rosin, RE resin, OR organic, IN inorganic) + activity (L, M, H) + halide (0 = none, 1 = present). ROL0 = rosin, low activity, halide-free (typical no-clean SMT); REH1 = resin, high activity, halides (needs cleaning). IN fluxes are highly corrosive and not used for electronics.
- **Copper mirror test** (as described here): L = no breakthrough of the copper film; M = ≤50% removed; H = >50% or complete removal.
- Selection: water-soluble for heavily oxidized parts, fully cleaned-board specs, or residue-free surfaces (conformal coating, test, optical inspection); no-clean where cleaning is impractical and residue is tolerable.

## Key Quotes
> "Never partially clean no-clean flux." — FAQ on partial cleaning

## Connections
- [[FluxClassification]] — concept page for the J-STD-004 code; this source supplies the plain-language decoding.
- [[FluxChemistry]] — no-clean vs. water-soluble tradeoffs.
- [[IndiumCorporation]] — technical content originator.
- [[what-a-j-std-004-classification-of-or-means-and-what-it-doesn-t-mean]] — qualifies the "OR = water-soluble" shorthand used here.

## Contradictions
- Simplifies J-STD-004: it defines activity level by the copper-mirror test alone, whereas [[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]] ties each activity letter to a halide-content band (L1 <0.5%, M1 0.5–2.0%, H1 >2.0%). The real standard combines several tests; neither source gives all of them.
- Maps no-clean to RO/RE and water-soluble to OR; [[what-a-j-std-004-classification-of-or-means-and-what-it-doesn-t-mean]] shows that low-residue no-clean pastes are commonly classed OR. Treat MTE's mapping as a rule of thumb.
- *Added 2026-12-06:* "renders it inert" is qualified by [[effect-of-flux-activator-reflow-flux-residue-climatic-reliability-springer-2023]]: at 60 °C / 98% RH the resin film of reflowed paste residue opened and released activator. Encapsulation holds under normal conditions, not under condensing humidity.
