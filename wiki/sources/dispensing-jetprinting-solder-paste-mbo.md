---
title: "Solder Paste Dispensing / Jetprinting Process (MBO)"
type: source
tags: [jetting, dispensing, vendor-product-page, alloys, j-std-004]
date: 2026-09-19
source_file: raw/dispensing-jetprinting-solder-paste-mbo.md
---

## Summary
A vendor product page from MBO (Métaux Blancs Ouvrés, France; ISO 9001 / IATF 16949) listing its solder pastes for manual/automatic dispensing and for jetting/jet-printing. Publication date is not given (the `date` above is the ingest date). Its most useful content is the melting-point table across sixteen alloys and the statement of which powder types MBO pairs with jet printing.

## Key Claims
- Pastes are approved by major dispensing-machine/head makers (Mycronic, Vermes, Musashi).
- Product grouping by flux class: no-clean lead-free ROL0 (SP 300 Di, RSN 70 LF Di, SIRIUS 1 LF Di, ORION 410 Di, ORION 414 LF JP), no-clean leaded ROL0 (RSN 70 Di, SIRIUS 1 Di, ORION 410 Di, ORION 414 JP), and water-cleanable ORL0 (CASCADE 1). Activated ROL1 versions on request; SIRIUS 1 MD is a ROL1 paste for high-temperature alloys.
- **Jet printing powder choice**: "JP" versions are dedicated to jet printing in class 6; jet-printing application is **Type 6 in SAC305** and **Type 5 for low-temperature and lead alloys**.
- Powders are spherical, oxide-free, from class 3 (25–45 µm) to class 6 (5–15 µm).
- **Alloy melting points (solidus / liquidus, °C)**: SAC387 217/eutectic; SAC305 217/220; Sn95Sb5 235/240; Sn96.5Ag3.5 221/eutectic; SnAgCu low-Ag variants 217/224–227; Sn97Cu3 227/310; Sn99CuSP 227/eutectic; SIA 139/189; Sn43Bi57 139/eutectic; Sn42Bi57.6Ag0.4 and Sn42Bi57Ag1 139/eutectic; Sn63Pb37 183/eutectic; Sn62Pb36Ag2 179/eutectic; Pb92.5Sn5Ag2.5 296/301; Sn18Pb32Bi50 98/eutectic.

## Key Quotes
> "Jet Printing application : Type 6 in SAC 305 (Sn96.5Ag3Cu0.5) and Type 5 for low temperature and lead alloys." — powder-selection note

## Connections
- [[SolderPasteJetting]] — concept page for jet printing/dispensing.
- [[SolderPowderParticleSize]] — Type 5/6 jetting powders.
- [[FluxChemistry]] — ROL0/ROL1/ORL0 flux classes used to label these pastes.
- [[differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing]] — SAC vs Sn-Pb melting points; this table adds Sn-Bi and other alloys.

## Contradictions
- None. Sn43Bi57 at 139 °C matches the low-temperature Sn-Bi alloys discussed in [[crystals-11-00733-pdf]]. Note the "Type 5 for low temperature" jetting statement differs from Indium's Type 6 SAC305 jetting paste ([[indium-corporations-new-type-6-jetting-solder-paste-hits-market]]) only in alloy scope, not conflicting.
- Marketing catalogue page: no test data; datasheet PDFs referenced were not ingested.
