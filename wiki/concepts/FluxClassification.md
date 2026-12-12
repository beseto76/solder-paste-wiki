---
title: "Flux Classification (IPC J-STD-004 Designators)"
type: concept
tags: [j-std-004, j-std-001, flux, halide, copper-mirror, classification]
sources: [back-to-the-basics-flux-mte-solutions-inc, flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac, j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder, what-a-j-std-004-classification-of-or-means-and-what-it-doesn-t-mean, choosing-the-correct-flux-types-and-their-advantages-disadvantages, how-to-select-solder-paste-flux-pcbcart, how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb, the-ipc-j-std-004-defines-solder-flux-classification-by-applying-several-different-test-results-to-a, deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]
last_updated: 2026-12-12
---

# Flux Classification (IPC J-STD-004 Designators)

## Definition
IPC J-STD-004 assigns each soldering flux a **four-character designator** built from test results: **composition** (2 letters) + **activity level** (1 letter) + **halide indicator** (0 or 1). It is a technical label for what the flux is made of and how aggressive it and its residue are, not a direct statement of whether cleaning is required. J-STD-001 then decides which designators may be used in an assembly.

## The code
| Part | Values | Meaning |
| --- | --- | --- |
| Composition | **RO** rosin, **RE** resin, **OR** organic, **IN** inorganic | Set by the largest weight-percent constituent of the flux's non-volatile portion |
| Activity | **L** low, **M** moderate, **H** high | Based on flux/residue tests (copper mirror, corrosion, SIR, halide) |
| Halide | **0** below the limit, **1** above it | J-STD-004B Amendment 1 (2011), by weight of flux solids: L0/M0/H0 <0.05%; L1 <0.5%; M1 0.5–2.0%; H1 >2.0%. The 1995 original set the 0 grade at 0.0%. |

Twelve designators per composition (e.g. ROL0, ROL1, ROM0, ROM1, ROH0, ROH1). Examples: **ROL0** = rosin, low activity, halide-free (typical no-clean SMT); **REH1** = resin, high activity, halides (needs cleaning); **ORL0** = organic, low activity, halide-free.

## Key Aspects
- **Composition class is by chemistry, not cleaning**: low- and zero-residue no-clean pastes contain little rosin or resin, so they classify as **OR**. "OR" therefore does not mean water-washable; ORL0 no-clean pastes are useful under underfill/conformal coating (rosin residue can cause voiding or poor adhesion) and for in-circuit test probing ([[what-a-j-std-004-classification-of-or-means-and-what-it-doesn-t-mean]]). Conversely, water-soluble fluxes are virtually always ORH or INH ([[choosing-the-correct-flux-types-and-their-advantages-disadvantages]]). The designator alone cannot identify the flux family: ROL1 could be full rosin or a rosin-containing no-clean; ORM0 could be a no-clean or a water-soluble.
- **OR by elimination**: the volatile portion (solvent) evaporates. Only the non-volatile portion (rosin/resin, activators, thixotropes) is ranked, and as supplied, not as post-reflow residue. When the rosin or resin is small, an organic activator or thixotrope becomes the largest constituent, so the flux falls into OR ([[orl0-not-water-washable]]).
- **Activity is earned by test results, not recipe**: the letter reflects how the flux and residue behave, not how much activator was added. Say "activity level," not "activator level" ([[flux-activity-copper-mirror-corrosion-tests]]).
- **Halogen vs. halide**: a halogen (F, Cl, Br, I) bound inside an activator molecule isn't an ion yet and evades unheated tests. Reflow heat releases it as a halide ion (Cl⁻, Br⁻), which Warton gives as the reason the 2011 method heats the sample first ([[rol0-vs-rol1-flux-designator]]). Warton describes cored wire; for paste this is disputed (see conflicts below).
- **Activity via tests**: [[back-to-the-basics-flux-mte-solutions-inc]] describes the copper mirror test (L no breakthrough; M ≤50% removed; H >50%/complete). This is a simplification of the multi-test standard: a flux must meet every requirement for its level, so the worst result decides. A flux that fails SIR even after cleaning doesn't qualify at any level ([[flux-activity-copper-mirror-corrosion-tests]]).
- **Halide detection has changed over time** ([[j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder]]): 1995 silver chromate (misses non-ionic halogens); 2004 (004A) optional ion chromatography; 2008 (004B) mandatory IC; 2011 (004B Amendment 1) heated extraction per IPC-TM-650 2.3.28.1 so halogen-containing activators decompose as in soldering (cored wire; the method itself is dated June 2004). The same flux can reclassify (Nexus Nu-Clear: ROL0 → ROL1 → ROM1) and datasheets not citing the 2011 method may hide halogens.
- **Halide effect**: halides boost organic-acid cleaning power and soldering speed, but can reactivate with moisture, giving corrosion and electromigration; encapsulating rosin reduces the risk. Halides are acceptable if tested to the latest revision and allowed by the J-STD-001 procedure or customer spec.
- **J-STD-001D §3.3** ([[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]]): flux per J-STD-004 or equivalent; activity levels **L0 and L1** of RO, RE or OR; **organic L1 not for no-clean soldering**; other classes need compatibility data; M or H fluxes not for tinning stranded wire; J-STD-001 Space Amendment prohibits ROM1 for certain operations.
- **Common practical picks** ([[how-to-select-solder-paste-flux-pcbcart]], [[how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb]]): ROL0 as the reference no-clean; REL0/ORL0 as other no-clean codes; water-soluble (ORM/ORH) for high-reliability with mandatory cleaning.

## Conflicts between sources
- **IPC-A-610 vs. J-STD-001 for the flux rule**: AIM says IPC-A-610 mandates ROL0 or ROL1 for Classes 1–3 ([[the-ipc-j-std-004-defines-solder-flux-classification-by-applying-several-different-test-results-to-a]]); the EPTAC slides place the requirement in J-STD-001D and allow L0/L1 of RO, RE and OR.
- **Halide bands vs. activity letters**: PCBCart says L means <0.5% halides, M 0.5–2.0%, H >2.0%; EPTAC shows those bands only for the "1" designators.
- **Halide-free threshold (resolved 2026-12-12)**: 0.0% is the 1995 limit, shown in the EPTAC table. <0.05% of flux solids is the J-STD-004B Amendment 1 limit, confirmed in IPC's public preview.
- **Bound halogens in paste (open)**: Warton says the halide test heats the sample and catches them, but for cored wire. The published paste method is an 80 °C soak, and Indium says the test is run on unheated flux ([[flux-activity-copper-mirror-corrosion-tests]]).
- **Standard revisions**: Warton (2020) treats 004B Amendment 1 (2011) as latest. The current revision is J-STD-004D (listed by ANSI as 2024), which no ingested source covers.

## Connections
- [[FluxChemistry]] — flux families and cleaning trade-offs.
- [[IPC]] — issuing body.
- [[SolderPaste]] — flux as one of the three formulation axes.
- [[RoHS]] — halogen-free trend.

## Sources
See frontmatter. Key: [[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]] (table), [[j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder]] (history), [[what-a-j-std-004-classification-of-or-means-and-what-it-doesn-t-mean]] (OR).
