---
title: "IPC (standards body)"
type: entity
tags: [standards-body, ipc, j-std-005, j-std-004, ipc-a-610]
sources: [e39-s05-03-timothy-o-neil-pdf, 43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-, ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots, solder-paste-type-3-vs-type-4-vs-type-5-pcbcart, solder-paste-wikipedia, solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb, differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing]
last_updated: 2026-12-12
---

# IPC (standards body)

## Definition
IPC (formerly "Institute for Printed Circuits," now used as a standalone name; also "IPC International, Inc.") is the electronics-industry standards association whose publications govern most of the material, process, and quality terminology used throughout this wiki. It was the single most-referenced-but-uncreated entity flagged by the [2026-08-14 lint pass](../lint-report.md) as a candidate missing entity page (mentioned across 3+ sources at the time).

## Key Standards Referenced in This Wiki
- **J-STD-005** — solder paste classification by particle size (Types 1–8); the basis for [[SolderPowderParticleSize]]. Full official table sourced from [[solder-paste-wikipedia]]; application/pitch guidance from [[solder-paste-type-3-vs-type-4-vs-type-5-pcbcart]] and [[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]].
- **J-STD-004 / J-STD-004B** — flux classification and requirements: a four-character designator of composition (RO/RE/OR/IN), activity (L/M/H) and halide (0/1). Revisions: 1995 original; 2004 J-STD-004A; 2008 J-STD-004B; 2011 J-STD-004B Amendment 1 (heated halide extraction per Warton, for cored wire; the method, IPC-TM-650 2.3.28.1, is dated June 2004); current revision J-STD-004D (listed by ANSI as 2024) — see [[FluxClassification]] and [[FluxChemistry]].
- **J-STD-001D §3.3** — restricts which flux designators may be used in an assembly (L0/L1 of RO/RE/OR; organic L1 not for no-clean); see [[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]].
- **J-STD-006B / Task Group 5-24b** — the Oct 2008 J-STD-006B carried a powder particle-size table that the Oct 2009 reissue removed, leaving J-STD-005 (Task Group 5-24b) to define powder types; Indium (2010) questioned the test methods for fine types — see [[solder-powder-types-3-4-5-6-7-indium-corporation]] and [[SolderPowderParticleSize]].
- **IPC-7525 / IPC-7527** — stencil design guidelines (aspect ratio > 1.5, area ratio > 0.66 for reliable release; fine-pitch aperture sizing/shape guidance) — see [[StencilPrinting]].
- **IPC-A-610** ("IPC-610") — Acceptability of Electronic Assemblies; the authoritative visual-criteria standard for judging acceptable solder joints. Notably, [[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]] carries "IPC-610" in its filename but does **not** actually contain IPC-610 defect-classification content — a gap the wiki has flagged since its first lint pass and which remains open.
- **J-STD-006C** — solder alloy/flux-cored/solid-solder-wire specification, referenced in [[kester-sac305]]'s alloy spec compliance statement.

## Connections
- [[SolderPowderParticleSize]] — governed by J-STD-005.
- [[StencilPrinting]] — governed by IPC-7525/7527 aperture-design guidance.
- [[FluxChemistry]], [[FluxClassification]] — governed by J-STD-004/004B and J-STD-001D.
- [[JEDEC]] — a separate standards body (reliability testing, moisture sensitivity) frequently co-referenced alongside IPC standards in the same sources.

## Sources
- [[e39-s05-03-timothy-o-neil-pdf]], [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]] — IPC-7525 aperture design guidance.
- [[solder-paste-wikipedia]] — full J-STD-005 and J-STD-004 classification tables.
- [[solder-paste-type-3-vs-type-4-vs-type-5-pcbcart]], [[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]] — applied J-STD-005 guidance and IPC-7525/7527/A-610 citations.
- [[kester-sac305]] — J-STD-006C alloy spec compliance.
- [[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]], [[j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder]], [[solder-powder-types-3-4-5-6-7-indium-corporation]] — J-STD-001D/004/005/006B details (added 2026-09-19).
