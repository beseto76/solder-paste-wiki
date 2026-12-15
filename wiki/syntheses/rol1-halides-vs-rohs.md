---
title: "Does ROL1 Mean Non-RoHS? Halides vs. RoHS Restricted Substances"
type: synthesis
tags: [rohs, flux, j-std-004, halide, halogen-free, compliance, customer-case]
sources: [back-to-the-basics-flux-mte-solutions-inc, flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac, j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder, differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing, kester-sac305]
last_updated: 2026-12-15
---

# Does ROL1 Mean Non-RoHS? Halides vs. RoHS Restricted Substances

**Question answered:** A no-clean paste datasheet says ROL1. Someone reads the "L1" as "contains halides" and concludes that the paste isn't RoHS compliant and can't ship to the EU. Is that right? What does RoHS restrict in a paste, what does ROL1 certify, and which document settles the question?

**Short answer: no.** The reasoning merges two separate questions: what is in the flux (a J-STD-004 classification) and what EU law restricts (RoHS). Halides are not on the RoHS list.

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
- **L**: low activity, rated by copper mirror, halide content, corrosion and SIR tests ([[flux-activity-copper-mirror-corrosion-tests]]). These tests rate the risk from the residue, not how well the flux solders.
- **1**: halide above the 0-grade limit, but under 0.5% by weight of flux solids. That 0.5% band is for L1 only. The **0** grade means halide below the 0-grade limit, which isn't necessarily zero: it's < 0.05% of flux solids in J-STD-004B Amendment 1 (2011). The 1995 original said 0.0% ([[rol0-vs-rol1-flux-designator]]).

So the reading is half right: ROL1 does mean the flux contains halide. Strictly, the "1" says that, not the "L". But J-STD-004 classifies the flux by composition, residue activity and halide content. It isn't a legal compliance status, and halide content is not a RoHS criterion.

## 3. Where halogens do matter

- **Halogen-free** requirements usually come from customer specs or eco-labels, often modeled on IEC 61249-2-21 (Cl < 900 ppm, Br < 900 ppm, total < 1500 ppm). That standard is written for PCB laminates; solder material specs borrow its limits, but it isn't a solder paste requirement in itself. If halogen-free is the real requirement, ROL1 may well fail it, and the answer is a halogen-free product, not a RoHS argument. *IEC limits: general knowledge, flagged as in [[rol0-vs-rol1-flux-designator]].*
- **ROL0 is not the same as halogen-free** either ([[rol0-vs-rol1-flux-designator]]).
- **REACH** is a separate EU regulation with its own substance list (SVHCs) and its own declaration.

## 4. How to settle the question

Keep the three questions apart, because each one has its own evidence:

| Question | What answers it |
|---|---|
| Does the flux contain halide? | The J-STD-004 code. The "1" in ROL1 means halide above the 0-grade limit. |
| Does the paste meet RoHS? | The paste manufacturer's RoHS Declaration of Conformity or material declaration (for example, IPC-1752A) for the exact product, alloy and part number. *(Document names are general regulatory knowledge.)* |
| Is the paste halogen-free? | Measured chlorine and bromine data, checked against the standard the requirement names, often IEC 61249-2-21. |

- **The datasheet's ROL1 code doesn't settle RoHS status either way.** Halides are not among the substances RoHS restricts, so the code neither proves nor rules out compliance.
- **Check the alloy first.** Confirm that the part number is a lead-free alloy and that a current declaration exists for that exact part number.
- **Check whether halogen-free is also required.** It is a different requirement from RoHS, and ROL1 may not meet it.

## 5. Variant: "Halogen-free is what makes a product RoHS compliant"

A related claim, for example from a medical device maker selling in Europe, is that a halogen-free paste is needed for RoHS compliance.

**Answer: no.** The lead-free alloy is what makes the paste RoHS compliant, mainly through lead at 0.1% (cadmium is 0.01%) in each homogeneous material (§1). A halogen-free paste made with a leaded alloy would still fail RoHS. A lead-free paste with halides can still pass.

**State the overlap precisely.**
- RoHS restricts two specific families of brominated flame retardants, PBB and PBDE, at 0.1% each. So bromine does come into RoHS, but only through those compounds. RoHS doesn't limit halogens or halides in general.
- Halogen-free doesn't even guarantee the PBDE limit. PBDE is roughly 70–83% bromine, so 0.1% PBDE is only about 700–830 ppm bromine, which is under a 900 ppm halogen-free limit. *(This is a calculation, not from an ingested source.)*
- **In precise terms:** RoHS restricts two specific families of brominated flame retardants (PBB and PBDE) at 0.1% each. It does not restrict halogens or halides in general. Halogen-free status is therefore neither required for nor proof of RoHS compliance.

**What to look for**
- **RoHS evidence:** the manufacturer's RoHS Declaration of Conformity for the exact part number and alloy, citing 2011/65/EU as amended by (EU) 2015/863, signed and dated. A material declaration or test data can support it. REACH needs its own declaration. *(Document names are general regulatory knowledge.)*
- **Halogen-free:** find out whether it's a real requirement (a product spec, an OEM, a sustainability program) and which standard it follows, often IEC 61249-2-21.
  - If it is a requirement, the evidence is measured chlorine and bromine data with the test method. A J-STD-004 code isn't evidence, because ROL0 isn't halogen-free.
  - If it isn't, RoHS alone gives no reason to change to a halogen-free paste. For a medical device, a paste change would go through change control and requalification.
- **Medical devices** are covered by RoHS but have their own exemptions *(general knowledge)*. Anything beyond the declaration is a question for a compliance specialist.

## Contradictions

- **Resolved 2026-12-12:** the 0-grade limit in §2. 0.0% and < 0.05% come from different J-STD-004 revisions.

- **Corrected 2026-11-25 (external gap review):**
  - §2 said the 0 grade means "none detected"; it now means below the 0-grade limit.
  - The activity test list now includes halide content.
  - J-STD-004 was called a "performance and reliability" classification. It's a classification, not a measure of soldering performance.
  - §3 now notes that IEC 61249-2-21 covers laminates.

  The fuller corrections are in [[rol0-vs-rol1-flux-designator]].

- **Reworded 2026-12-15:** the two draft replies in §4 and §5 were replaced with neutral guidance. The second one also said a paste "already meets RoHS" without checking its alloy or declaration; that claim is gone.
- **Reply template, corrected 2026-11-21 (template since removed):** the §4 draft offered "[ROL0 / halogen-free product]," which implied that ROL0 means halogen-free, contradicting §3. It was changed to offer only a halogen-free product, with measured chlorine and bromine data.
- **[[RoHS]] and [[FluxChemistry]] conflated halogen-free flux with RoHS compliance** ("halogen-free no-clean flux (ROL0) ... aligns with RoHS"). That is the same confusion as in the question above. Corrected on both pages on 2026-10-05 with a dated note; the original wording came from [[solder-paste-wikipedia]] and [[differences-between-water-soluble-and-no-clean-solder-paste]].

## Related

- [[rol0-vs-rol1-flux-designator]], [[FluxClassification]], [[RoHS]], [[IPC]]
- [[0201-tombstoning-diagnosis]] and [[cold-paste-condensation-solder-balling]] — the other cases in this lesson series.
