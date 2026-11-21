---
title: "Flux: Removing Existing Oxide vs. Preventing New Oxide"
type: synthesis
tags: [flux, oxide, activators, wetting, reflow, chemistry]
sources: [back-to-the-basics-flux-mte-solutions-inc, differences-between-water-soluble-and-no-clean-solder-paste, rehology-wetting-characterizations-flux-smta-pdf, what-is-solder-paste-koki-company-limited, how-to-select-solder-paste-flux-pcbcart, how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb, e39-s05-03-timothy-o-neil-pdf, solder-paste-type-3-vs-type-4-vs-type-5]
last_updated: 2026-11-21
---

# Flux: Removing Existing Oxide vs. Preventing New Oxide

**Question answered:** Is flux removing oxide that's already on the powder and pad surfaces, or mainly preventing new oxide from forming during reflow, or both? What's happening chemically?

**Short answer:** Both, but they are not equal jobs. The chemical work is **removing oxide that already exists** on the powder particles, pads and leads. **Preventing re-oxidation** is mostly a physical blanket effect that only has to last until the solder is molten and has wetted. Every flux-function source in the wiki lists both, plus lowering molten-solder surface tension ([[what-is-solder-paste-koki-company-limited]], [[how-to-select-solder-paste-flux-pcbcart]], [[FluxChemistry]]).

## 1. Removing existing oxide (the primary job)

- Every surface in the joint is oxidized: each solder particle, the Cu pad and the component termination. Without flux, oxidized surfaces give "cold, insufficient or no joints" ([[back-to-the-basics-flux-mte-solutions-inc]]).
- **The powder carries most of the oxide load.** Finer powder has much more surface area (Type 4 ≈ +20%, Type 5 ≈ +75% vs. Type 3), which is why finer pastes show more graping and random solder balling: particles fail to shed their oxide skins and coalesce ([[solder-paste-type-3-vs-type-4-vs-type-5]], [[SolderPowderParticleSize]], [[PostReflowDefects]]).
- **The reaction starts before the oven.** Paste stored at room temperature thickens and prints less consistently because of flux/surface-oxide interaction in the jar ([[e39-s05-03-timothy-o-neil-pdf]]). KOKI gives "oxidation and powder-flux reaction" as the reason for refrigeration ([[what-is-solder-paste-koki-company-limited]]).

## 2. Preventing new oxide (a time-limited blanket)

- During preheat and soak the flux coats the metal and shields it from air ([[what-is-solder-paste-koki-company-limited]], [[how-to-select-solder-paste-flux-pcbcart]]). It must be "active enough to clean surfaces but stable until the alloy reaches liquidus" ([[how-to-select-solder-paste-flux-pcbcart]]).
- **Failure modes come from the flux being used up:**
  - At SAC305's 240–250 °C peaks, flux that burns off early causes poor wetting and graping ([[FluxChemistry]]).
  - **Head-and-Pillow**: warped-BGA corner balls touch the paste late, after the paste has lost oxide-removal capacity ([[rehology-wetting-characterizations-flux-smta-pdf]], [[WettingBehavior]]).
  - A 20 s paste preheat delay raised wetting time 50% and cut wetting force ~10%, because low-boiling flux components evaporated and oxide removal became less efficient. Reflowing the ball twice cut wetting force only ~6%. Flux depletion mattered more than extra oxide on the ball ([[rehology-wetting-characterizations-flux-smta-pdf]]).

## 3. The chemistry

### What the wiki's sources say
- Paste flux is resin (rosin or synthetic) + **activators** + thixotropic agents + solvents ([[what-is-solder-paste-koki-company-limited]]). The activators remove the oxide.
- **Water-soluble fluxes** use water-soluble **organic acids and amine compounds** ([[differences-between-water-soluble-and-no-clean-solder-paste]]); JLCPCB names adipic, glutaric and citric acid ([[how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb]]). **No-clean fluxes** use weak organic acids (pKa > 4.5) that decompose above ~250 °C, plus chelating agents ([[how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb]]).
  - *Wording (corrected 2026-11-21):* this line used to call them "strong organic acids," following JLCPCB. That means stronger than the weak no-clean acids, not strong acids. With customers, say "organic acids and amines." Calling them "strong acids" is misleading and puts customers off a product we sell.
- **Halide activators** work faster but raise corrosion and electromigration risk. Since 2011, J-STD-004 heats the flux before the halide test so halogen activators decompose as they would in soldering ([[FluxChemistry]], [[FluxClassification]]).
- **Activity (L/M/H)** is graded partly by the copper-mirror test: how much of a thin copper film the flux strips ([[back-to-the-basics-flux-mte-solutions-inc]]).
- In **no-clean** flux, the rosin/resin encapsulates leftover activator after reflow and renders it inert. That is why partial cleaning is dangerous: it can break the encapsulant and re-expose the activator ([[back-to-the-basics-flux-mte-solutions-inc]]).

### General chemistry (not yet sourced in the wiki)
> The points below are standard soldering chemistry but are **not stated by any ingested source**. Treat them as unverified until a supporting source is ingested.

- Standard paste flux **dissolves oxide as a metal salt** (an acid-base reaction). It does not reduce the oxide back to metal:
  - SnO + 2 RCOOH → Sn(RCOO)₂ + H₂O
  - Cu₂O / CuO + RCOOH → Cu carboxylates (the green/blue tint sometimes seen in residue)
- Rosin's main component, **abietic acid**, is itself a weak carboxylic acid. It becomes active once the rosin melts and also forms the protective blanket.
- **Halide activators** (amine hydrohalides) release HCl/HBr on heating, forming Sn/Cu halides faster than weak organic acids can.
- The metal salts dissolve into the molten flux. Molten solder then wets the clean metal, displaces the flux and forms the intermetallic bond ([[IntermetallicCompounds]]).
- True chemical **reduction** of oxide to metal happens only in reducing atmospheres such as formic-acid vapor or H₂ reflow. KOKI lists a formic-acid reflow article that hasn't been ingested ([[what-is-solder-paste-koki-company-limited]]).
- **Nitrogen reflow** is the atmospheric version of the prevention job. It lowers O₂ so less new oxide forms, but it removes nothing. The wiki mentions N₂ only as optional.

## Data gaps
- No ingested source gives the actual reaction equations, activation temperatures or the fate of the metal salts in the residue.
- A flux-chemistry textbook chapter or an activator supplier's technical note would fill this. KOKI's formic-acid reflow article would add the reducing-atmosphere case.

## Sources
- [[FluxChemistry]], [[FluxClassification]], [[WettingBehavior]], [[PostReflowDefects]], [[SolderPowderParticleSize]], [[IntermetallicCompounds]]
- [[back-to-the-basics-flux-mte-solutions-inc]]
- [[rehology-wetting-characterizations-flux-smta-pdf]]
- [[what-is-solder-paste-koki-company-limited]]
- [[how-to-select-solder-paste-flux-pcbcart]]
- [[how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb]]
- [[e39-s05-03-timothy-o-neil-pdf]]
- [[solder-paste-type-3-vs-type-4-vs-type-5]]
