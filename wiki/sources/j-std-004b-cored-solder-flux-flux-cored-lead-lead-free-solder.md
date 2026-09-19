---
title: "J-STD-004B: Cored Solder Flux Q&A (Warton Solder Products)"
type: source
tags: [j-std-004, halide, flux, cored-wire, standards-history]
date: 2020-01-24
source_file: raw/j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder.md
---

## Summary
A UK cored-wire manufacturer's (Warton Solder Products) Q&A on J-STD-004, last updated 24 Jan 2020. Its core value is the **revision history of halide testing** across J-STD-004 (1995) to J-STD-004B Amendment 1 (2011) and a worked table showing how the same fluxes were reclassified as tests improved. It is about cored solder wire rather than paste, but the standard governs both.

## Key Claims
- J-STD-004 (IPC) regulates flux in cored wire and solder paste; latest version at the time is **J-STD-004B Amendment 1 (2011)**. IPC-TM-650 2.3.28.1 is the halide test method (flux extracted from melted wire, ion chromatography). Before J-STD-004, wire flux fell under BS 5625, with reliability tests set by BT, the UK MoD and Bellcore; ISO 9454-1:2016 is a parallel flux standard.
- **Revision history of halide detection**: 1995 original — silver chromate wet-chemical test (misses non-ionic halogen activators); 2004 J-STD-004A — optional ion chromatography (IC) or silver chromate; 2008 J-STD-004B — mandatory IC (detects ionic halides present before soldering but not non-ionic halogens that decompose during soldering); 2011 Amendment 1 — heat-assisted extraction so halogen activators decompose and are detected as they would be in soldering.
- **Reclassification examples (1995 → 2004 → 2008 → 2011)**: Nexus Nu-Clear ROL0 → ROL0 → ROL1* → ROM1*; Nexus Gold ROL0 → ROL0 → ROL1* → ROL1; Nexus Space ROL0 throughout; Autosol RA ROL1 → ROL1 → ROM1* → ROM1; Autosol SRA ROM1 throughout; Future HF ROL0 throughout (asterisk marks a class shift in the source).
- **Halogen-activated fluxes** are the biggest concern: they only become halides on heating, so a datasheet not citing IPC-TM-650 2.3.28.1 may hide them and not comply with the latest standard.
- Halides increase the cleaning power of organic acids and soldering speed; lower halide gives more reliable joints but slower soldering. They can reactivate with moisture (corrosion, electromigration); in cored wire they are encapsulated in rosin. Halides need not be avoided if tested to the latest standard and permitted by the J-STD-001 procedure/customer spec.
- **Choosing**: halide-free = ROL0; up to 0.5% = ROL1; 0.5–2% (faster flowing) = ROM1. J-STD-001 Space Amendment specifically prohibits ROM1 solder for certain operations.

## Key Quotes
> "Halogen activated fluxes do not turn into halides until the point of use when heat is applied, which means that the halides are hidden when the correct procedures are not followed." — "What are the changes?"

## Connections
- [[FluxClassification]] — halide-test history and reclassification.
- [[IPC]] — J-STD-004 revision history.
- [[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]] — the halide bands ROL1/ROM1 refer to.
- [[RoHS]] — halogen-free trend in flux.

## Contradictions
- Dates the standard's revisions as 1995 / 2004 / 2008 / 2011; other wiki sources do not give revision dates, so no direct conflict. Note that [[FluxChemistry]] previously described ROL0 as "ROL0 per J-STD-004B", which this source qualifies: a flux classed ROL0 under older test methods may be ROL1/ROM1 under the 2011 method.
- The source is a manufacturer promoting its own fluxes; asterisked footnote meaning is inferred.
