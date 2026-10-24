---
title: "Does ROL1 Mean Non-RoHS? Halides vs. RoHS Restricted Substances"
type: synthesis
tags: [rohs, flux, j-std-004, halide, halogen-free, compliance, customer-case]
sources: [back-to-the-basics-flux-mte-solutions-inc, flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac, j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder, differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing, kester-sac305]
last_updated: 2026-10-05
---

# Does ROL1 Mean Non-RoHS? Halides vs. RoHS Restricted Substances

**Question answered:** A customer's compliance manager writes: "Your no-clean paste datasheet says ROL1. Our compliance team says the 'L1' means it contains halides, so it's not RoHS compliant and we can't ship to the EU. Please confirm." Do you confirm? What does RoHS restrict in a paste, what does ROL1 certify, and how do you reply without making a regulatory claim you can't support?

**Short answer: don't confirm.** The email merges two separate questions: what is in the flux (a J-STD-004 classification) and what EU law restricts (RoHS). Halides are not on the RoHS list.

## 1. What RoHS restricts

EU RoHS (Directive 2011/65/EU, as amended by 2015/863) restricts ten substances, each with a maximum concentration **in any homogeneous material**:

| Substance | Limit |
|---|---|
| Lead (Pb) | 0.1% |
| Mercury (Hg) | 0.1% |
| Cadmium (Cd) | 0.01% |
| Hexavalent chromium (Cr⁶⁺) | 0.1% |
| PBB, PBDE (specific brominated flame retardants) | 0.1% |
| DEHP, BBP, DBP, DIBP (phthalates) | 0.1% each |

*The full ten-substance list and the 2015/863 amendment are general regulatory knowledge, not yet supported by an ingested source.* The wiki's sources cover the lead limit ([[RoHS]], [[kester-sac305]], [[differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing]]).

For a solder paste, the item that matters in practice is **lead**, and it depends on the **alloy**, not the flux. SAC305 and other lead-free alloys meet it; SnPb does not unless a specific exemption applies.

PBB and PBDE contain bromine, which may be the source of the confusion, but they are specific flame-retardant compounds, not flux activators and not a general ban on halogens.

## 2. What ROL1 certifies

ROL1 is an **IPC J-STD-004 flux classification** ([[FluxClassification]], [[rol0-vs-rol1-flux-designator]]):
- **RO**: rosin-based.
- **L**: low activity (copper mirror, corrosion and SIR tests; [[flux-activity-copper-mirror-corrosion-tests]]).
- **1**: contains halide, below 0.5% by weight for the L class. The **0** grade means none detected.

So the compliance team is half right: ROL1 does mean the flux contains halide. Strictly, the "1" says that, not the "L". But J-STD-004 is a **performance and reliability** classification, not a legal compliance status, and halide content is not a RoHS criterion.

## 3. Where halogens do matter

- **Halogen-free** requirements usually come from customer specs or eco-labels, often modeled on IEC 61249-2-21 (Cl < 900 ppm, Br < 900 ppm, total < 1500 ppm). If that is the customer's real requirement, ROL1 may well fail it, and the answer is a halogen-free product, not a RoHS argument. *IEC limits: general knowledge, flagged as in [[rol0-vs-rol1-flux-designator]].*
- **ROL0 is not the same as halogen-free** either ([[rol0-vs-rol1-flux-designator]]).
- **REACH** is a separate EU regulation with its own substance list (SVHCs) and its own declaration.

## 4. How to reply without overclaiming

Correct the technical misunderstanding, point to formal documents for the legal status, and ask what they actually need.

> Subject: RE: ROL1 classification and RoHS status — [product name]
>
> Hi [Name],
>
> Thanks for checking before shipping. There are two separate questions in here, so I'll take them in turn.
>
> **ROL1 is a flux classification, not a compliance status.** It comes from IPC J-STD-004: RO = rosin-based, L = low activity, and the "1" means the flux contains a low level of halide. Your team is right that the "1" indicates halide. However, halides are not among the substances restricted by EU RoHS, so the ROL1 classification by itself does not determine RoHS status.
>
> **For RoHS status, please rely on our formal documentation rather than the datasheet.** I've attached [our RoHS Declaration of Conformity / IPC-1752A material declaration] for [product name, alloy, part number], issued by our regulatory group. If your team has questions beyond what's in it, I'll connect you with them directly.
>
> **One question back:** does your requirement also include halogen-free (for example, a customer spec based on IEC 61249-2-21 limits)? That is a different requirement from RoHS, and ROL1 may not meet it. If it applies, we have [ROL0 / halogen-free product] and can send its documentation.
>
> Best regards,
> [Name]

The reply confirms only what can be shown on paper: the flux code is defined by IPC, and RoHS status comes from the signed declaration, not from the applications engineer. Before sending, confirm the alloy on their part number is lead-free and that a current declaration exists for that exact SKU.

## Contradictions

- **[[RoHS]] and [[FluxChemistry]] conflated halogen-free flux with RoHS compliance** ("halogen-free no-clean flux (ROL0) ... aligns with RoHS"). That is the same confusion the compliance manager made. Corrected on both pages on 2026-10-05 with a dated note; the original wording came from [[solder-paste-wikipedia]] and [[differences-between-water-soluble-and-no-clean-solder-paste]].

## Related

- [[rol0-vs-rol1-flux-designator]], [[FluxClassification]], [[RoHS]], [[IPC]]
- [[0201-tombstoning-diagnosis]] and [[cold-paste-condensation-solder-balling]] — the other cases in this lesson series.
