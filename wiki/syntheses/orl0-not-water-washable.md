---
title: "Why ORL0 Doesn't Mean Water-Washable"
type: synthesis
tags: [flux, j-std-004, cleaning, no-clean, water-soluble, misconception, customer-case]
sources: [back-to-the-basics-flux-mte-solutions-inc, choosing-the-correct-flux-types-and-their-advantages-disadvantages, deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo, dispensing-jetprinting-solder-paste-mbo, what-a-j-std-004-classification-of-or-means-and-what-it-doesn-t-mean, optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s, differences-between-water-soluble-and-no-clean-solder-paste, how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb]
last_updated: 2026-11-21
---

# Why ORL0 Doesn't Mean Water-Washable

**Question answered:** A customer says: "We're moving from ROL0 to ORL0 because 'OR' means organic, so it's water-washable. That way we can clean the boards and stop worrying about residue." Where's the error, and what's the risk if they act on that belief?

## 1. Where the error is

**"OR" says what the flux is made of, not how you clean it.** In J-STD-004, the first two letters classify the flux by its main non-volatile ingredient, the part left behind once the solvent evaporates:
- **RO** if that's rosin, **RE** if it's synthetic resin, and **OR** ("organic") if it's neither ([[FluxClassification]], [[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]]).
- "Organic" just means *not rosin or resin based*. It says nothing about whether water dissolves the residue.

**Volatile vs. non-volatile.** The *volatile* portion is mainly solvent, which evaporates in preheat and reflow. The *non-volatile* portion is what doesn't evaporate: rosin or resin, activators, and thixotropic agents ([[flux-oxide-removal-vs-prevention]]). Only the non-volatile portion is ranked. J-STD-004B §3.3.1.1 classes the flux by "the largest weight percent constituent of its non-volatile portion" (test method IPC-TM-650 2.3.34) ([[what-a-j-std-004-classification-of-or-means-and-what-it-doesn-t-mean]]).

**Why low-residue no-cleans land in OR (by elimination).** These pastes are designed to contain very little rosin or resin. Take that out, and the largest remaining solid ingredient is something like the weak organic-acid activators or a castor-oil-derived thixotrope ([[FluxChemistry]]). Both are organic, but neither is rosin, resin or inorganic, so the flux classes as **OR**. OR is a leftover category: a flux gets there by having little rosin, not by containing anything water-soluble. Cut the rosin far enough and a ROL0-type no-clean becomes ORL0 on paper, with no change in how it cleans. *Which ingredient actually tops the list in a given paste isn't stated by any ingested source.*

**The class describes the flux as supplied, not the residue after reflow.** The ranking is done on the flux, not on what's left on the board, and the residue is what a wash line actually has to remove. No-clean activators are chosen to break down above ~250 °C ([[flux-oxide-removal-vs-prevention]]). Castor-oil thixotropes are waxy and repel water *(general chemistry, not sourced)*. So an aqueous wash may dissolve some leftover acid and leave the waxy part behind, which is a partial clean.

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
- In a **rosin-based** no-clean, the rosin melts in reflow and then hardens into a glassy, water-repellent layer over the leftover activators (the ingredients that cleaned the metal). Moisture can't reach them, so they stay inactive ([[back-to-the-basics-flux-mte-solutions-inc]]).
- A **low-residue OR** no-clean has little or no rosin, so it leaves little or no such layer. It depends more on its activators breaking down in reflow so that little active material is left. *(Inference from the sources, not stated by any of them.)* Either way, the residue is designed to stay on the board, untouched.
- A cleaning step that breaks the layer, or dissolves only part of the residue, without removing the activators leaves active chemistry exposed on the board.
- *Correction (2026-11-21):* this bullet used to say every no-clean residue "seals in" its activators. That only holds where there's enough rosin or resin to form the layer.
- That leads to corrosion, current leakage between conductors, and electrochemical migration (metal growing between conductors until it shorts them).
- They end up with a *less* reliable board than if they had never washed it ([[back-to-the-basics-flux-mte-solutions-inc]], [[FluxChemistry]]).

> "Never partially clean no-clean flux." — [[back-to-the-basics-flux-mte-solutions-inc]]

**2. They'll believe the boards are clean when they aren't.** "Stop worrying about residue" means they're likely to cut back on residue checks just as the residue becomes a real risk. Trouble often shows up later, in humid conditions in the field, not at final test.

**3. They didn't need to change paste to start cleaning.** If the actual goal is cleaned boards, they can likely keep the ROL0. Rosin residue is commonly cleaned with a solvent or a water wash with added cleaning agents (saponifiers), rather than plain water. Switching paste brings a requalification burden for no benefit. *General knowledge, not yet supported by an ingested source.*

**4. If they do get a true water-soluble paste, the stakes rise.** That paste is high activity. Its residue *must* be fully removed, typically with a three-step wash (pre-wash, main wash, rinse), or it corrodes the board ([[FluxChemistry]], [[differences-between-water-soluble-and-no-clean-solder-paste]]). Under low-clearance parts such as BGAs and QFNs, wash water may not reach all the residue (*general knowledge*). A process with an incomplete wash would be worse than their current no-clean ROL0.

### Why water-soluble residue *can* come off vs. why it *must*

- **Can come off:** its ingredients dissolve in water. It uses water-soluble organic acids and amine compounds in a glycol-type carrier ([[FluxChemistry]], [[differences-between-water-soluble-and-no-clean-solder-paste]]). That's a solubility property, separate from activity.
- **Must come off:** high activity. The residue is still active after soldering.
- **Why it has no rosin:** rosin doesn't dissolve in water, so adding it would stop the residue washing off in plain water. It doesn't need rosin's protective layer either, because the residue isn't meant to stay. The trade-off is that the wash becomes mandatory.
- **If it's left unwashed:** the residue soaks up moisture *(general knowledge)* and conducts. That causes current leakage, corrosion of copper and joints, and electrochemical migration, where metal grows between conductors until it shorts them ([[FluxChemistry]], [[back-to-the-basics-flux-mte-solutions-inc]]). It usually shows up later in humid service, not at final test.
- **Customer language:** call them "organic acids and amines," not "strong acids" ([[flux-oxide-removal-vs-prevention]]).

## 3. What to tell them

1. **Decide the process first, then pick the paste.** If the decision is to clean, choose a paste the supplier explicitly states is water-cleanable, with a named wash process. Don't choose by designator.
2. **Ask the supplier directly** whether a given ORL0 paste is no-clean or water-cleanable, and what cleaning process they validated it with.
3. **Validate the clean on their own boards** with cleanliness testing: ionic contamination and SIR, and check under the low-clearance parts.
4. **If they stay no-clean, don't wash at all.** Either clean completely with a validated process, or leave the residue alone.

### Variant: the QE email (2026-11-21 session)

> "Your datasheet says this no-clean paste is classified ORL0. 'OR' means organic, and organic fluxes are water-soluble, so we're going to put it through our aqueous wash line. Confirm?"

Answer: **no.**
- The datasheet calls the paste **no-clean**, and that settles the cleaning question, not the "OR".
- "OR" only says the largest solid ingredient isn't rosin, resin or inorganic. Organic doesn't mean water-soluble.
- **L** doesn't fit a water-soluble flux either. Those are virtually always ORH or INH.
- An aqueous wash risks a partial clean (§2), leaving the board less reliable than not washing at all.
- If they need cleaned boards, choose a paste sold as water-cleanable, with a named wash process, and validate it on their boards.

## Related

- [[rol0-vs-rol1-flux-designator]]: what each character of the designator means.
- [[flux-activity-copper-mirror-corrosion-tests]]: how the L / M / H activity level is tested.
- [[FluxClassification]], [[FluxChemistry]]
