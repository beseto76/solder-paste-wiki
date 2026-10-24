---
title: "Why ORL0 Doesn't Mean Water-Washable"
type: synthesis
tags: [flux, j-std-004, cleaning, no-clean, water-soluble, misconception, customer-case]
sources: [back-to-the-basics-flux-mte-solutions-inc, choosing-the-correct-flux-types-and-their-advantages-disadvantages, deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo, dispensing-jetprinting-solder-paste-mbo, what-a-j-std-004-classification-of-or-means-and-what-it-doesn-t-mean, optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s, differences-between-water-soluble-and-no-clean-solder-paste]
last_updated: 2026-10-04
---

# Why ORL0 Doesn't Mean Water-Washable

**Question answered:** A customer says: "We're moving from ROL0 to ORL0 because 'OR' means organic, so it's water-washable. That way we can clean the boards and stop worrying about residue." Where's the error, and what's the risk if they act on that belief?

## 1. Where the error is

**"OR" says what the flux is made of, not how you clean it.** In J-STD-004, the first two letters classify the flux by its main non-volatile ingredient, the part left behind once the solvent evaporates:
- **RO** if that's rosin, **RE** if it's synthetic resin, and **OR** ("organic") if it's neither ([[FluxClassification]], [[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]]).
- "Organic" just means *not rosin or resin based*. It says nothing about whether water dissolves the residue.

**The activity letter doesn't fit either.** Real water-soluble fluxes are aggressive by design and are virtually always **ORH or INH** (high activity), not L ([[choosing-the-correct-flux-types-and-their-advantages-disadvantages]]).

**What ORL0 can actually be:**

| ORL0 product type | Cleaning | Source |
|---|---|---|
| Ultra-low-residue or zero-resin **no-clean** paste | Designed to be left on the board; often chosen because it works well under underfill or conformal coating | [[what-a-j-std-004-classification-of-or-means-and-what-it-doesn-t-mean]], [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]] |
| **Water-cleanable** paste (for example MBO CASCADE 1) | Washed | [[dispensing-jetprinting-solder-paste-mbo]] |

Two products with the identical ORL0 code can need completely different cleaning processes. The same problem runs the other way: ORM0 could be an alcohol-based no-clean, a VOC-free no-clean, or a water-soluble flux ([[choosing-the-correct-flux-types-and-their-advantages-disadvantages]]). **The designator alone cannot tell you how to clean.** Only the supplier's datasheet, which should name the cleaning chemistry and process, can.

**Source conflict:** [[back-to-the-basics-flux-mte-solutions-inc]] maps no-clean to RO/RE and water-soluble to OR. That is the same shortcut the customer made. Treat it as a rough rule of thumb, not a classification rule ([[FluxClassification]]).

## 2. The risk if they act on it

**1. Partial cleaning: the worst outcome, and a likely one.** If the ORL0 paste they buy is a no-clean and they put it through a water wash, the water may not fully dissolve the residue. It can dissolve or disturb *part* of it.
- A no-clean residue is safe because the inactive part of the residue seals in what's left of the activators, the ingredients that cleaned the metal.
- A cleaning step that breaks that seal without removing the activators leaves active chemistry exposed on the board.
- That leads to corrosion, current leakage between conductors, and electrochemical migration (metal growing between conductors until it shorts them).
- They end up with a *less* reliable board than if they had never washed it ([[back-to-the-basics-flux-mte-solutions-inc]], [[FluxChemistry]]).

> "Never partially clean no-clean flux." — [[back-to-the-basics-flux-mte-solutions-inc]]

**2. They'll believe the boards are clean when they aren't.** "Stop worrying about residue" means they're likely to cut back on residue checks just as the residue becomes a real risk. Trouble often shows up later, in humid conditions in the field, not at final test.

**3. They didn't need to change paste to start cleaning.** If the actual goal is cleaned boards, they can likely keep the ROL0. Rosin residue is commonly cleaned with a solvent or a water wash with added cleaning agents (saponifiers), rather than plain water. Switching paste brings a requalification burden for no benefit. *General knowledge, not yet supported by an ingested source.*

**4. If they do get a true water-soluble paste, the stakes rise.** That paste is high activity. Its residue *must* be fully removed, typically with a three-step wash (pre-wash, main wash, rinse), or it corrodes the board ([[FluxChemistry]], [[differences-between-water-soluble-and-no-clean-solder-paste]]). Under low-clearance parts such as BGAs and QFNs, wash water may not reach all the residue (*general knowledge*). A process with an incomplete wash would be worse than their current no-clean ROL0.

## 3. What to tell them

1. **Decide the process first, then pick the paste.** If the decision is to clean, choose a paste the supplier explicitly states is water-cleanable, with a named wash process. Don't choose by designator.
2. **Ask the supplier directly** whether a given ORL0 paste is no-clean or water-cleanable, and what cleaning process they validated it with.
3. **Validate the clean on their own boards** with cleanliness testing: ionic contamination and SIR, and check under the low-clearance parts.
4. **If they stay no-clean, don't wash at all.** Either clean completely with a validated process, or leave the residue alone.

## Related

- [[rol0-vs-rol1-flux-designator]]: what each character of the designator means.
- [[flux-activity-copper-mirror-corrosion-tests]]: how the L / M / H activity level is tested.
- [[FluxClassification]], [[FluxChemistry]]
