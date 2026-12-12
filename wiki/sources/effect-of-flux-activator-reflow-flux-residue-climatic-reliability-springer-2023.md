---
title: "Effect of Flux Activator in Reflow Process Related Flux Residue on the Climatic Reliability of Surface-Mount Electronic Devices (DTU, 2023)"
type: source
tags: [flux, residue, no-clean, activators, weak-organic-acid, halogen, humidity, sir, corrosion, reliability]
date: 2023-06-09
source_file: raw/effect-of-flux-activator-reflow-flux-residue-climatic-reliability-springer-2023.md
---

## Summary
An open-access paper by Feng Li, Anish Rao Lakkaraju, Morten Stendahl Jellesen and Rajan Ambat (Technical University of Denmark) in *Journal of Materials Science: Materials in Electronics* 34, 1315 (2023). Four SAC305 reflow pastes with the same resin, solvent and surfactant, differing only in activator package, were reflowed onto SIR comb patterns and dummy SMT parts and exposed to humidity. The residues took up water, opened and blistered, and released conductive activator. Leakage current depended on the activator: a halogen-containing paste failed by electrochemical migration, and a weak-organic-acid + amine paste gave the lowest leakage.

## Key Claims
- **Pastes:** SP1 = two weak organic acids (WOAs); SP2 = one WOA; SP3 = one WOA + one amine + one halide; SP4 = two WOAs + one halogen. Same resin, ester and alcohol solvents, surfactant and SAC305 alloy in all four.
- **Residue opens up under humidity.** At 60 °C and 98% RH the residue films of SP1 and SP4 opened and blistered. Extracted-solution conductivity rose with exposure time, from activators released as the film opened. Hygroscopic activators (two WOAs blended, or halogen) sped up hydrolytic breakdown of the resin, because their deliquescence relative humidity is low (65–78% RH for halogen salts).
- **The activator sets the leakage current.**
  - SP4 (halogen): electrochemical-migration failure, from low deliquescence humidity and ionization of the halogen under humid conditions.
  - SP2 (single WOA): higher leakage than SP1 despite lower extract conductivity, because its residue spread over a larger area. Moisture ionized the WOA's carboxyl group and the residue bridged the biased electrodes.
  - SP3 (WOA + amine, plus a halide): lowest leakage, even though it also contains a halide. The authors attribute this to acid–base neutralization of the WOA by the amine, and to the amine binding dissolved metal ions.
- **Residue spreading matters, not just conductivity.** How far the residue spreads after reflow depended on the activator package.
- **Stand-off height:** under a low stand-off part, capillary action holds residue between the joints, where it is a path for current when wet. Raising stand-off from 0.5 to 1 mm raised impedance and can leave a flux-free gap between joints if the residue spreads little.
- **Conclusion:** adding a functional organic amine to the flux can improve the electrochemical reliability of reflow paste.

## Key Quotes
> "The increased conductivity value for extracted solutions were due to the release of different activators due to the opening up of the residue film." — conclusion

## Connections
- [[FluxChemistry]] — no-clean residue isn't permanently inert; activator choice sets humidity risk.
- [[ReliabilityTesting]] — climatic SIR and impedance testing of flux residue (a humidity test of the residue, not of joint fatigue).
- [[flux-oxide-removal-vs-prevention]] — source for the no-clean residue caveat.
- [[back-to-the-basics-flux-mte-solutions-inc]] — the encapsulation claim this paper qualifies.
- [[behavior-of-halide-free-carboxylic-acid-based-flux-ecs-2012]] — also proposes amine additives.
- [[orl0-not-water-washable]] — residue behavior of low-residue no-cleans.

## Contradictions
- Qualifies [[back-to-the-basics-flux-mte-solutions-inc]], which says the rosin/resin "renders inert" the leftover activator. Here the resin film broke down under 60 °C / 98% RH and released activator. Both can be true: encapsulation holds under normal conditions and fails under condensing humidity.
- [[does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]] found ROL0 and ROL1 pastes both comfortably passed J-STD-004B SIR. That is a standard SIR test, not this harsher climatic exposure, and its halogenated paste's halide form is not stated, so the results don't conflict.
- The pastes are lab formulations, not named commercial products, and the paper doesn't give their J-STD-004 classes.
