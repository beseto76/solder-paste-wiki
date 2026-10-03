---
title: "ROL0 vs. ROL1: Decoding the J-STD-004 Flux Designator"
type: synthesis
tags: [flux, j-std-004, j-std-001, halide, classification, customer-case, medical]
sources: [back-to-the-basics-flux-mte-solutions-inc, flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac, j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder, choosing-the-correct-flux-types-and-their-advantages-disadvantages, deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]
last_updated: 2026-10-03
---

# ROL0 vs. ROL1: Decoding the J-STD-004 Flux Designator

**Question answered:** A medical device customer writes: "Our spec calls out ROL0 flux. Your datasheet says your no-clean paste is ROL1. Can we use it?" What does each part of R-O-L-0 mean, which standard defines it, what does the 0 vs. 1 difference actually mean, and how should we answer?

## 1. What R-O-L-0 means

The code comes from **IPC J-STD-004**, "Requirements for Soldering Fluxes" (current revision J-STD-004B, with a 2011 amendment). Every flux gets a four-character label based on test results ([[FluxClassification]], [[IPC]]):

| Characters | Meaning | Options |
|---|---|---|
| **RO** | **Composition**: what the main non-volatile part of the flux is made of | **RO** rosin (natural), **RE** resin (synthetic), **OR** organic (no rosin or resin base), **IN** inorganic |
| **L** | **Activity**: how aggressive the flux and its leftover residue are | **L** low, **M** moderate, **H** high. Set by copper mirror, corrosion and SIR tests; see [[flux-activity-copper-mirror-corrosion-tests]] |
| **0** | **Halide indicator**: whether halides (chloride, bromide) are present | **0** none detected, **1** present |

So **ROL0** is a rosin-based flux with low activity and no halides. That's the standard no-clean profile ([[back-to-the-basics-flux-mte-solutions-inc]]). **ROL1** is the same in every way except the last character: rosin-based, low activity, but with some halide.

Two things the code does **not** tell you:
- **Whether the board must be cleaned.** The code describes chemistry, not cleaning. A "no-clean" claim comes from the supplier's data and the customer's process.
- **The exact formulation.** A ROL1 could be a full rosin flux or a no-clean with some rosin in it ([[choosing-the-correct-flux-types-and-their-advantages-disadvantages]]).

## 2. The difference between 0 and 1

**Both are still low activity.** ROL1 has passed the same low-activity tests as ROL0. The only difference is the halide content:

| Designator | Halide content (by weight) |
|---|---|
| **L0** | None detected: **< 0.05%** ([[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]]) or **0.0%** ([[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]]). See the open conflict below. |
| **L1** | **< 0.5%** |
| M1 / H1, for comparison | 0.5–2.0% / > 2.0% |

**Why halides matter** ([[FluxClassification]]):
- They make the flux clean the metal more effectively, so solder wets faster and more reliably, especially on oxidized or hard-to-solder surfaces.
- The risk: halide residue left on the board can absorb moisture and become active again. That can cause corrosion and electrochemical migration, where metal grows between conductors and causes leakage or shorts. The surrounding rosin seals the residue in and reduces this risk.
- This is why reliability-focused specs, including many medical ones, call out L0.

**The test has changed over time** ([[j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder]]):

| Year | Halide test |
|---|---|
| 1995 | Silver chromate wet-chemical test, which misses halogen-containing ingredients that aren't already in ionic form |
| 2004 (J-STD-004A) | Ion chromatography allowed as an option |
| 2008 (J-STD-004B) | Ion chromatography required |
| 2011 (004B Amendment 1) | Sample heated before measuring (IPC-TM-650 2.3.28.1), so halogen-containing ingredients break down the way they do during soldering |

A flux labeled ROL0 under the 1995 method could test as ROL1 today without any change to its chemistry. Ask which revision the customer's spec cites, and which revision our datasheet was tested to.

## 3. Answer to the customer: not a straight yes

- **J-STD-001 itself would allow ROL1.** J-STD-001D §3.3 permits L0 and L1 fluxes of rosin, resin or organic composition, except that organic L1 can't be used for no-clean soldering ([[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]]). But the customer's own spec is stricter: it says ROL0. A customer spec overrides the general standard, so using ROL1 is a **spec deviation** that only the customer can approve.
- **Medical devices raise the bar.** Changing a material named in the spec will likely need a formal change through their quality system, plus reliability evidence on their own assembly (SIR and electrochemical migration testing).

**Suggested reply**
1. "As written, no. Your spec requires ROL0 and our paste is ROL1, so it would need a deviation that your engineering team approves."
2. Offer our **ROL0 paste** if we make one in the same alloy and powder type. That's the easiest path.
3. If they still want this paste, offer the data a deviation would need:
   - The actual measured halide content, ideally well under the 0.5% maximum
   - Which J-STD-004 revision it was tested to
   - SIR, corrosion and electrochemical migration results
   - Whether they clean the boards after soldering

**ROL0 is not the same as "halogen-free."** Halogen-free is a separate rule (for example IEC 61249-2-21: chlorine and bromine each under 900 ppm, 1500 ppm total). If their spec also says halogen-free, check that as a separate requirement. *This figure is general knowledge, not yet supported by an ingested source.*

## Open conflicts

- **What "0" means for halide content:** < 0.05% vs. 0.0% (see the table in section 2). Unresolved until J-STD-004B itself is ingested.
- **Which document restricts flux in an assembly:** AIM attributes a "ROL0 or ROL1" rule to IPC-A-610, while EPTAC places it in J-STD-001D §3.3 ([[FluxClassification]]).

## Related

- [[flux-activity-copper-mirror-corrosion-tests]]: how the L / M / H level is tested.
- [[orl0-not-water-washable]]: why the composition letters (OR, RO) don't tell you how to clean.
- [[FluxClassification]], [[FluxChemistry]], [[IPC]]
