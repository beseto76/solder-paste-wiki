---
title: "Does Solder Particle Size Impact the Electrical Reliability of a No-Clean Solder Paste Flux Residue? (Indium, APEX 2016)"
type: source
tags: [flux, oxide, activators, particle-size, surface-area, no-clean, sir, residue, indium]
date: 2016-03-01
source_file: raw/does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium.md
---

## Summary
An Indium Corporation technical paper by Eric Bastow, first presented at APEX 2016. It asks whether finer powder, which gives the flux more oxide to remove, leaves more activator by-products in a no-clean residue and so hurts electrical reliability. It sets out the theory (surface area per mass, and what the activator-oxide reaction actually is), then tests halogen-free ROL0 and halogenated ROL1 pastes with Type 3, 4.5 and 6 powder on IPC-B-24 boards using J-STD-004B SIR. It found no measurable effect of particle size, or of the two flux chemistries, on SIR.

## Key Claims
- **Surface area is a theoretical ratio from mean particle size.** Table 1, "Theoretical mean particle size surface area ratio for a given mass of powder", takes the range midpoints: Type 3 (25–45 µm, mean 35) 1.00; Type 4 (20–38, mean 29) 1.21; Type 4.5 (20–32, mean 26) 1.35; Type 5 (15–25, mean 20) 1.75; Type 6 (5–15, mean 10) 3.50.
- **More area, more flux work.** Going from Type 3 to Type 4.5 means the flux "has to work 35% harder, potentially consuming 35% more activators and producing 35% more flux/metal oxide by-products." Small changes in the size distribution matter most for ultrafine powders (Types 6–8).
- **Where the oxide comes from:** powder manufacture and handling, plus oxidation during reflow, "especially in an air reflow environment." It can be minimized but not prevented.
- **Flux does not reduce oxide.** The paper says it is wrong to think the activators reduce metal oxides back to metal (for example SnO₂ → Sn, or oxide + hydrogen → metal + water); that is not what happens in a ROL0 or ROL1 paste. The activators convert the oxides into compounds that are soluble in the flux, and the flux then washes those away so the metal can coalesce and wet.
  - Halogenated activator: metal oxide + halogenated activator → metal salt + X + Y.
  - Halogen-free (organic) activator: metal oxide + organic activator → organometallic compound + X + Y.
- **Fate of the by-products:** the metal salts and organometallic compounds become trapped and encapsulated in the no-clean flux residue. Finer powder means more of them in the residue.
- **Test:** ROL0 and ROL1 pastes, each with Type 3, Type 4.5 and Type 6 powder, four boards per case plus two blank controls; one common air Pb-free reflow profile, peak about 239 °C. Metal load fell slightly with finer powder (89% to 88% for ROL0), a confounder the paper notes.
- **Result:** every case stayed above J-STD-004B's 100 MΩ minimum. The ROL0 results were "virtually identical" across Types 3, 4.5 and 6; ROL1 varied a little more. Five of the six cases averaged higher SIR than the blank controls. The author's conclusion: nothing in the data suggests particle size has a significant measurable effect on the SIR of a no-clean paste, and neither flux type was clearly better or worse. Possible confounders are differing oxide levels on the powders and boards, and the metal-load differences.

## Key Quotes
> "The flux vehicle does not reduce or convert the metal oxides back to pure metal." — background section

## Connections
- [[SolderPowderParticleSize]] — the theoretical surface-area table, and the reason figures differ between sources.
- [[FluxChemistry]] — the activator–oxide reaction and what happens to its by-products.
- [[flux-oxide-removal-vs-prevention]] — supplies the sourced chemistry and the residue data gap.
- [[IndiumCorporation]] — author's employer.
- [[ReliabilityTesting]] — J-STD-004B SIR as a residue reliability test.
- [[solder-paste-type-3-vs-type-4-vs-type-5]] — gives the same ~+20% / +75% figures without the method.

## Contradictions
- **Resolves** the open surface-area conflict in [[solder-paste-type-3-vs-type-4-vs-type-5]]: its Type 5 +75% matches this table (mean 20 µm), whereas [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]] (also Indium) lists the same 15–25 µm range but an "approximate" ratio of 1.9× (and 3.7 for Type 6 vs. 3.50 here), without saying how it was computed. 1.9× implies an effective Type 5 size of about 18 µm rather than the 20 µm midpoint (back-calculated: 35 ÷ 1.9). Either way, these are geometric estimates, not measurements, and the number depends on the size assumed.
- Agrees with [[back-to-the-basics-flux-mte-solutions-inc]] that no-clean residue encapsulates what is left. [[effect-of-flux-activator-reflow-flux-residue-climatic-reliability-springer-2023]] shows that encapsulation can open up under condensing humidity. The two used different tests: SIR per J-STD-004B here, a harsher 60 °C / 98% RH climatic exposure there.
- [[behavior-of-halide-free-carboxylic-acid-based-flux-ecs-2012]] describes the reaction products as "stable metal carboxylate salts on the surface"; this paper says they are soluble in the flux and washed away. Both describe salt formation, not reduction. They differ only on where the salt ends up.
