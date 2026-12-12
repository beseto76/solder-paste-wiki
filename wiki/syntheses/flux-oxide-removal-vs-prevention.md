---
title: "Flux: Removing Existing Oxide vs. Preventing New Oxide"
type: synthesis
tags: [flux, oxide, activators, wetting, reflow, chemistry, residue]
sources: [back-to-the-basics-flux-mte-solutions-inc, differences-between-water-soluble-and-no-clean-solder-paste, rehology-wetting-characterizations-flux-smta-pdf, what-is-solder-paste-koki-company-limited, how-to-select-solder-paste-flux-pcbcart, how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb, e39-s05-03-timothy-o-neil-pdf, solder-paste-type-3-vs-type-4-vs-type-5, does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium, behavior-of-halide-free-carboxylic-acid-based-flux-ecs-2012, effect-of-flux-activator-reflow-flux-residue-climatic-reliability-springer-2023, optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]
last_updated: 2026-12-12
---

# Flux: Removing Existing Oxide vs. Preventing New Oxide

**Question answered:** Is flux removing oxide that's already on the powder and pad surfaces, or mainly preventing new oxide from forming during reflow, or both? What's happening chemically?

**Short answer:** Both, but they are not equal jobs. The chemical work is **removing oxide that already exists** on the powder particles, pads and leads. **Preventing re-oxidation** is mostly a physical blanket effect that only has to last until the solder is molten and has wetted. Every flux-function source in the wiki lists both, plus lowering molten-solder surface tension ([[what-is-solder-paste-koki-company-limited]], [[how-to-select-solder-paste-flux-pcbcart]], [[behavior-of-halide-free-carboxylic-acid-based-flux-ecs-2012]], [[FluxChemistry]]).

## 1. Removing existing oxide (the primary job)

- Every surface in the joint is oxidized: each solder particle, the Cu pad and the component termination. Without flux, oxidized surfaces give "cold, insufficient or no joints" ([[back-to-the-basics-flux-mte-solutions-inc]]). Powder oxide comes from manufacture and handling, and more forms during reflow, "especially in an air reflow environment" ([[does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]]).
- **The powder carries most of the oxide load.** Finer powder has more surface area for the same mass: Type 4 1.21×, Type 4.5 1.35×, Type 5 1.75×, Type 6 3.50× Type 3 ([[does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]]; [[solder-paste-type-3-vs-type-4-vs-type-5]] rounds these to +20% and +75%). Finer pastes show more graping and random solder balling, because particles fail to shed their oxide skins and coalesce ([[SolderPowderParticleSize]], [[PostReflowDefects]]).
  - These are **geometric estimates, not measurements** of oxide or activator use. Indium computes them from the midpoint of each size range ("theoretical mean particle size"). Another Indium table gives Type 5 as 1.9× for the same 15–25 µm range without saying how ([[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]]). Indium's reading: +35% area means the flux "has to work 35% harder, potentially consuming 35% more activators."
- **The reaction starts before the oven.** Paste stored at room temperature thickens and prints less consistently because of flux/surface-oxide interaction in the jar ([[e39-s05-03-timothy-o-neil-pdf]]). KOKI gives "oxidation and powder-flux reaction" as the reason for refrigeration ([[what-is-solder-paste-koki-company-limited]]).

## 2. Preventing new oxide (a time-limited blanket)

- During preheat and soak the flux coats the metal and shields it from air ([[what-is-solder-paste-koki-company-limited]], [[how-to-select-solder-paste-flux-pcbcart]]). It must be "active enough to clean surfaces but stable until the alloy reaches liquidus" ([[how-to-select-solder-paste-flux-pcbcart]]).
- **Failure modes come from the flux being used up:**
  - At SAC305's 240–250 °C peaks, flux that burns off early causes poor wetting and graping ([[FluxChemistry]]).
  - **Head-and-Pillow**: warped-BGA corner balls touch the paste late, after the paste has lost oxide-removal capacity ([[rehology-wetting-characterizations-flux-smta-pdf]], [[WettingBehavior]]).
  - A 20 s paste preheat delay raised wetting time 50%, because low-boiling flux components evaporated and oxide removal became less efficient. Reflowing the ball twice showed no clear trend in wetting time. The authors conclude that paste aging matters more than ball aging ([[rehology-wetting-characterizations-flux-smta-pdf]]). *Corrected 2026-12-12: this bullet also set a ~10% force loss from the delay against ~6% from the ball. The 10% included the ball's 6%; the delay alone was about 5%, so force doesn't separate the two.*

## 3. The chemistry

### What the wiki's sources say
- Paste flux is resin (rosin or synthetic) + **activators** + thixotropic agents + solvents ([[what-is-solder-paste-koki-company-limited]]). The activators remove the oxide.
- **The activators dissolve the oxide; they don't reduce it to metal.** Indium calls the reduction picture (for example SnO₂ → Sn, or oxide + hydrogen → metal + water) a common mistake for ROL0 and ROL1 pastes. Instead the activators turn the oxide into compounds that dissolve in the flux, and the flux carries them away so the metal can coalesce and wet ([[does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]]):
  - halogenated activator: metal oxide → **metal salt**
  - organic (halogen-free) activator: metal oxide → **organometallic compound**
  - for a carboxylic acid on copper oxide: **CuO + 2RCOOH → Cu(RCOO)₂ + H₂O**, giving a copper carboxylate salt ([[behavior-of-halide-free-carboxylic-acid-based-flux-ecs-2012]], a two-page meeting abstract)
- **Where the products go:** in a no-clean paste the metal salts and organometallic compounds end up trapped in the flux residue. Finer powder means more of them there ([[does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]]).
- **Water-soluble fluxes** use water-soluble **organic acids and amine compounds** ([[differences-between-water-soluble-and-no-clean-solder-paste]]); JLCPCB names adipic, glutaric and citric acid ([[how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb]]). **No-clean fluxes** use weak organic acids (pKa > 4.5) that decompose above ~250 °C, plus chelating agents ([[how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb]]). Amine additives are proposed to speed the acid–oxide reaction ([[behavior-of-halide-free-carboxylic-acid-based-flux-ecs-2012]]).
  - *Wording (corrected 2026-11-21):* this line used to call them "strong organic acids," following JLCPCB. That means stronger than the weak no-clean acids, not strong acids. With customers, say "organic acids and amines." Calling them "strong acids" is misleading and puts customers off a product we sell.
- **Halide activators** work faster but raise corrosion and electromigration risk. Since 2011, J-STD-004 heats the flux before the halide test so halogen activators decompose as they would in soldering ([[FluxChemistry]], [[FluxClassification]]).
- **Activity (L/M/H)** is graded partly by the copper-mirror test: how much of a thin copper film the flux strips ([[back-to-the-basics-flux-mte-solutions-inc]]).

### No-clean residue: encapsulated, not harmless
- In **no-clean** flux, the rosin/resin encapsulates leftover activator after reflow. That is why partial cleaning is dangerous: it can break the encapsulant and re-expose the activator ([[back-to-the-basics-flux-mte-solutions-inc]]). A low-residue OR no-clean has little rosin to do this ([[orl0-not-water-washable]]).
- **No-clean doesn't mean residue-free or always harmless.** Residue can be tacky, foul test probes and spoil conformal-coating adhesion, so high-reliability work often washes no-clean boards ([[how-to-select-solder-paste-flux-pcbcart]]).
- **Under condensing humidity the encapsulation can fail.** At 60 °C / 98% RH, residue films opened and blistered and released activator. Leakage current depended on the activator: a halogen-containing paste failed by electrochemical migration, a single weak organic acid that spread widely leaked more than a two-acid blend, and an acid + amine package leaked least ([[effect-of-flux-activator-reflow-flux-residue-climatic-reliability-springer-2023]]).
- **Under standard SIR the residue held up, whatever the powder size.** ROL0 and ROL1 pastes with Type 3, 4.5 and 6 powder all stayed well above J-STD-004B's 100 MΩ limit, with no measurable effect of particle size. So the extra by-products from finer powder did not show up as an SIR penalty in that test ([[does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]]).

### General chemistry (not yet sourced in the wiki)
> The points below are standard soldering chemistry but are **not stated by any ingested source**. Treat them as unverified until a supporting source is ingested.

- The tin equivalent of the copper reaction: SnO + 2 RCOOH → Sn(RCOO)₂ + H₂O. Copper carboxylates explain the green/blue tint sometimes seen in residue.
- Rosin's main component, **abietic acid**, is itself a weak carboxylic acid. It becomes active once the rosin melts and also forms the protective blanket.
- **Halide activators** (amine hydrohalides) release HCl/HBr on heating, forming Sn/Cu halides faster than weak organic acids can. (Indium gives only the generic "metal salt" form.)
- Molten solder wets the cleaned metal, displaces the flux and forms the intermetallic bond ([[IntermetallicCompounds]]).
- True chemical **reduction** of oxide to metal happens only in reducing atmospheres such as formic-acid vapor or H₂ reflow. Indium names oxide + hydrogen as the reduction route that paste flux does *not* use, but no ingested source describes reducing-atmosphere reflow. KOKI lists a formic-acid reflow article that hasn't been ingested ([[what-is-solder-paste-koki-company-limited]]).
- **Nitrogen reflow** is the atmospheric version of the prevention job. It lowers O₂ so less new oxide forms, but it removes nothing. The wiki mentions N₂ only as optional, and Indium notes that more oxide forms in air reflow.

## Data gaps
- Activation temperatures of individual activators, and measured (not geometric) oxide loads by powder type.
- Reducing-atmosphere reflow (formic acid, H₂) and nitrogen's measured effect. KOKI's formic-acid reflow article, or the full Wakeel et al. 2021 no-clean flux review (*Microelectronics Reliability*, only its abstract has been read), would help.
- A tin-oxide reaction and halide-activator chemistry from a primary source.

## Changes from review (2026-12-06)
An outside rewrite of this page was checked against the sources. Accepted: the surface-area figures are geometric estimates; no-clean residue isn't harmless; the balanced CuO equation. All three are now sourced through new ingests ([[does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]], [[behavior-of-halide-free-carboxylic-acid-based-flux-ecs-2012]], [[effect-of-flux-activator-reflow-flux-residue-climatic-reliability-springer-2023]]). Not accepted: dropping the removal-vs-prevention asymmetry, the source links, the wetting measurements and the unverified flags. The reviewer's two "unverified" items were already sourced: the 20 s preheat test ([[rehology-wetting-characterizations-flux-smta-pdf]]) and the 2011 heated halide test ([[FluxClassification]]; also checked against IPC's J-STD-004B Amendment 1 contents list).

## Sources
- [[FluxChemistry]], [[FluxClassification]], [[WettingBehavior]], [[PostReflowDefects]], [[SolderPowderParticleSize]], [[IntermetallicCompounds]], [[orl0-not-water-washable]]
- [[does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]]
- [[behavior-of-halide-free-carboxylic-acid-based-flux-ecs-2012]]
- [[effect-of-flux-activator-reflow-flux-residue-climatic-reliability-springer-2023]]
- [[back-to-the-basics-flux-mte-solutions-inc]]
- [[differences-between-water-soluble-and-no-clean-solder-paste]]
- [[rehology-wetting-characterizations-flux-smta-pdf]]
- [[what-is-solder-paste-koki-company-limited]]
- [[how-to-select-solder-paste-flux-pcbcart]]
- [[how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb]]
- [[e39-s05-03-timothy-o-neil-pdf]]
- [[solder-paste-type-3-vs-type-4-vs-type-5]]
- [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]]
