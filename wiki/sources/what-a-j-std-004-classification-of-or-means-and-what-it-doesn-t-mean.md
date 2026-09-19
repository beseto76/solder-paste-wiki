---
title: "What a J-STD-004 Classification of \"OR\" Means and What It Doesn't Mean (Indium Corporation)"
type: source
tags: [j-std-004, flux, organic, no-clean, low-residue, indium]
date: 2026-09-19
source_file: raw/what-a-j-std-004-classification-of-or-means-and-what-it-doesn-t-mean.md
---

## Summary
A short Indium Corporation blog post explaining why an "OR"-classified flux or paste is not necessarily water-washable: the RO/RE/OR/IN classification is by the largest weight-percent constituent of the non-volatile portion, and rosin/resin-free low-residue no-clean materials therefore classify as OR. The post is undated (`date` above is the ingest date); the "example of J-STD test results" figure did not survive the scrape.

## Key Claims
- Most SMT fluxes and pastes are RO or OR, occasionally RE. ROL0/ROL1 are recognized as no-clean; OR is often wrongly assumed to mean water-washable.
- Per J-STD-004B §3.3.1.1, a flux is classed RO, RE, OR or IN "based upon the largest weight percent constituent of its non-volatile portion" (test method IPC-TM-650 2.3.34).
- Low- or zero-residue no-clean pastes have little or no rosin/resin, so **OR** is the only sensible class available; many OR materials therefore need no cleaning.
- **Why low-residue OR no-clean is useful**: assemblies to be coated with underfill, conformal coating or other encapsulation (traditional rosin/resin no-clean residue can cause voiding or poor adhesion), and boards for in-circuit or probe testing (no residue to gum up probes).

## Key Quotes
> "Don't wrongly dismiss the usage of an OR material thinking that it requires cleaning (water washable)." — conclusion

## Connections
- [[FluxClassification]] — composition-class definition and OR clarification.
- [[FluxChemistry]] — ultra-low-residue flux context (see also [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]]).
- [[IndiumCorporation]] — publisher.

## Contradictions
- **Contradicts the simplified mappings** in [[back-to-the-basics-flux-mte-solutions-inc]] (water-soluble = OR; no-clean = RO/RE) and partly in [[differences-between-water-soluble-and-no-clean-solder-paste]]; it agrees with [[how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb]], which lists ORL0 as a standard no-clean class.
- Contradicts the existing [[FluxChemistry]] framing that J-STD-004 classifies flux into "rosin / water-soluble / no-clean" by residue: the standard's letters describe composition, activity and halide content, not cleaning requirement. FluxChemistry has been amended accordingly.
