---
title: "Flux Classification – Part 1: Interpretation of J-STD-001 and J-STD-004 Regarding Fluxes (EPTAC)"
type: source
tags: [flux, j-std-001, j-std-004, halide, training, webinar]
date: 2026-09-19
source_file: raw/flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac.md
---

## Summary
Slides from an EPTAC (IPC training provider) webinar on how J-STD-001D and J-STD-004 treat solder flux. Undated (a "Part 2" webinar on 17 October is announced; `date` above is the ingest date). Roughly 100 image placeholders hide most slide graphics; the text that survives is the standards excerpts, which makes this the wiki's most direct statement of the J-STD-004 flux identification table and the J-STD-001D flux requirements.

## Key Claims
- **J-STD-004 identification system (Table 1-1)**: composition RO (rosin), RE (resin), OR (organic), IN (inorganic); flux/residue activity L, M, H; halide by weight: **L0/M0/H0 = 0.0%**, **L1 <0.5%**, **M1 0.5–2.0%**, **H1 >2.0%**. So 12 designators per composition (e.g. ROL0, ROL1, ROM0, ROM1, ROH0, ROH1) across four compositions.
- Fluxes are characterized as L (low or no flux/residue activity), M (moderate) or H (high).
- **J-STD-001D §3.3 Flux**: shall be per J-STD-004 or equivalent; shall conform to flux activity levels **L0 and L1** of rosin, resin or organic materials; **organic L1 shall not be used for no-clean soldering**; other activity levels/materials require available compatibility data; **M or H fluxes shall not be used for tinning stranded wires**; previously qualified flux/paste process combinations need no additional testing.
- **J-STD-001 material and process control**: changes to flux, solder paste, cleaning media, solder, soldering system, solder mask or metallization (and board suppliers) require documented validation of acceptability. Nonconforming materials/processes are dispositioned when they produce a listed defect.

## Key Quotes
> "Organic flux activity level L1 shall not be used for no-clean soldering." — J-STD-001D §3.3, as quoted in the slides

## Connections
- [[FluxClassification]] — concept page using this table.
- [[IPC]] — issuing body for J-STD-001/004.
- [[FluxChemistry]] — flux-family context.

## Contradictions
- **Contradicts the AIM post** ([[the-ipc-j-std-004-defines-solder-flux-classification-by-applying-several-different-test-results-to-a]]) on where the flux restriction lives and what it allows: AIM attributes a "ROL0 or ROL1 in Class 1, 2, 3" mandate to IPC-A-610; here the flux rule is in J-STD-001D and permits L0/L1 of RO, RE **and** OR (with OR L1 barred for no-clean). AIM's version omits RE and OR.
- Corrects a simplification in [[how-to-select-solder-paste-flux-pcbcart]], which presents halide bands as if they define the activity letters alone; here the bands attach to the "1" (halide present) designators, with "0" fixed at 0.0%.
