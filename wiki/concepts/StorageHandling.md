---
title: "Solder Paste Storage & Handling"
type: concept
tags: [storage, handling, shelf-life, pot-life, refrigeration]
sources: [solder-paste-storage-handling-best-practices-indium-corporation, solder-paste-wikipedia, solder-paste-type-3-vs-type-4-vs-type-5-pcbcart, ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots, what-is-solder-paste-koki-company-limited, solder-paste-type-3-vs-type-4-vs-type-5, the-ipc-j-std-004-defines-solder-flux-classification-by-applying-several-different-test-results-to-a, optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s, jet-printing-dispensing-solder-paste-solutions-inventec-performance-chemicals]
last_updated: 2026-09-19
---

# Solder Paste Storage & Handling

## Definition
The lifecycle practices governing solder paste from receipt through use — refrigerated storage, conditioning to room temperature before printing, pot/stencil life during a production run, and mid-run partial-container handling — that determine whether the paste's rheological and wetting properties remain within spec at the point of printing.

## Key Aspects
- **Standard refrigerated storage**: 0–10 °C, airtight container ([[solder-paste-wikipedia]]); [[kester-sac305]]'s bar-alloy analog recommends 10–40 °C dry, non-corrosive storage (a different product form, not directly comparable). Raw solder powder oxidizes on air exposure, so exposure should be minimized during any handling step.
- **Receiving check**: paste arriving warmer than ~100 °F (~38 °C) signals possible temperature-excursion damage in transit ([[solder-paste-storage-handling-best-practices-indium-corporation]]). Cartridges should be stored tip-down.
- **Damage symptoms**: mild flux separation on opening is normal; extreme separation, crustiness, or dryness at the edges are red flags. Stir only with a plastic spatula — never mechanical equipment.
- **Conditioning before use**: remove from refrigeration ahead of printing and let it reach room temperature naturally — cited times range from ~2–3 hours for 500–600 g containers ([[solder-paste-storage-handling-best-practices-indium-corporation]]) to ~3–4 hours in the operator-training source ([[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]]), likely reflecting different container sizes. A room-temperature water bath can safely speed conditioning; paste should never be placed on a heater/radiator. [[solder-paste-type-3-vs-type-4-vs-type-5-pcbcart]] separately warns that allowing paste to reach room temperature before opening avoids condensation-driven moisture contamination.
- **Pot/stencil life**: paste on the stencil degrades as flux alcohols evaporate (viscosity drift) over the working session, worsened by ambient temperature/humidity/airflow — idle printers may need paste kneaded before resuming. A normal 8-hour shift should be covered by one paste "bead"; some formulations (e.g. Indium8.9HF) are cited as tolerating far longer exposure (a full weekend on the stencil) without significant performance loss, though this isn't recommended as standard practice.
- **Partial-container reuse**: once opened, never re-refrigerate paste. Room-temperature shelf life for an opened, closed container varies by formulation — cited as up to ~1 month for one product. Containers should stay closed (lid/cap on) when not actively dispensing.
- **Shelf life and finer powder** (added 2026-09-19): [[what-is-solder-paste-koki-company-limited]] gives **6–12 months unopened and refrigerated**, after which viscosity rises and paste hardens (some pastes are room-temperature stable). [[solder-paste-type-3-vs-type-4-vs-type-5]] adds that Type 4/5 pastes typically have shorter shelf life than Type 3 (T4 ≈ +20%, T5 ≈ +75% powder surface area per equal mass, so faster flux-powder reaction) and can show more random solder balling and graping; [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]] adds that finer powder shortens stencil life (4–8 h is the usual high-volume requirement), while a Type 7 paste showed stable tack for 24 h at 50% RH and no print change after a 1 h pause. For jetting/dispensing pastes ([[SolderPasteJetting]]), [[jet-printing-dispensing-solder-paste-solutions-inventec-performance-chemicals]] stresses monitoring paste viscosity and storage conditions to avoid clogging.
- **Warm-up time reconciliation**: an AIM post gives a "**4–6 hour rule**" for opening refrigerated paste, warm naturally (no force warming), then stir by hand with a spatula ([[the-ipc-j-std-004-defines-solder-flux-classification-by-applying-several-different-test-results-to-a]]). This is longer than the ~2–4 h quoted above; the figures likely reflect container size and vendor caution, and no source ties a specific time to a specific container mass except the Indium interview (500–600 g ≈ 2–3 h).
- **Environmental control during use**: [[solder-paste-type-3-vs-type-4-vs-type-5-pcbcart]] recommends 20–25 °C / 40–60% RH ambient conditions "for optimum paste performance," most plausibly describing the print-room environment rather than cold storage (see that source's Contradictions note) — finer particle-size pastes (Type 4/5) are flagged as more oxidation-sensitive and requiring tighter environmental control.

## Connections
- [[SolderPaste]] — storage/handling as a precondition for the paste performing to its rheological/wetting specification at print time.
- [[SolderPasteRheology]] — viscosity increase with paste age/storage temperature (already characterized quantitatively from the Intel rheology study) is the underlying mechanism behind shelf-life and pot-life limits.
- [[IndiumCorporation]] — primary source entity for the conditioning/pot-life guidance here.
- [[SolderPowderParticleSize]] — finer powder types (Type 4/5) carry tighter storage/environmental requirements due to greater oxidation susceptibility.
- [[cold-paste-condensation-solder-balling]] — case: a cold jar opened and stirred, the resulting balling/graping, and how to answer a supervisor who wants to warm jars on the oven.

## Sources
- [[solder-paste-storage-handling-best-practices-indium-corporation]] — receiving, refrigeration, conditioning, pot-life, and partial-container reuse guidance.
- [[solder-paste-wikipedia]] — canonical 0–10 °C refrigerated storage figure and oxidation-on-exposure note.
- [[solder-paste-type-3-vs-type-4-vs-type-5-pcbcart]] — environmental-control (temperature/humidity) recommendations and condensation-avoidance guidance.
- [[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]] — prior operator-training conditioning-time figure (~3-4 hours).
