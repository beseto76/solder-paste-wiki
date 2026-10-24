---
title: "Solder Paste (Wikipedia)"
type: source
tags: [reference, ipc-j-std-005, ipc-j-std-004, rheology, spi, defects]
date: unknown
source_file: raw/solder-paste-wikipedia.md
---

## Summary
The Wikipedia reference article on solder paste — composition, deposition methods, reflow process basics, the full official IPC J-STD-005 particle-size classification table (Types 1–8), flux-type classification (rosin/water-soluble/no-clean per J-STD-004), named rheological properties (viscosity, thixotropic index, slump, working life, tack, response-to-pause), storage guidance, and common defects including Head-in-Pillow. Serves as a foundational cross-reference for several concept pages already in the wiki; the article itself flags a citation-needed/needs-more-citations banner, so figures should be treated as generally reliable but not authoritatively sourced.

## Key Claims
- **Definition/use**: powdered solder suspended in flux paste; deposited via stencil printing (most common), pneumatic dispensing, pin transfer, or jet/inkjet-style printing. After placement, reflow melts the paste; "Time Above Liquidus" is the key thermal-profile window, requiring a gentle ramp (to avoid explosive-expansion solder balling) followed by rapid cool-down.
- **Full IPC J-STD-005 particle-size table (Types 1–8)**, more complete than the wiki's existing Type-3/4/5/6-only coverage: Type 1 (150–75 µm), Type 2 (75–45 µm, mesh −200/+325), Type 3 (45–25 µm, mesh −325/+500, "AGS"), Type 4 (38–20 µm, mesh −400/+635, "DAP"), Type 5 (25–10 µm, mesh −500/+635, "KBP"), Type 6 (15–5 µm, mesh −635), Type 7 (11–2 µm), Type 8 (8–2 µm).
- **Flux classification (IPC J-STD-004)**: three types — rosin-based (natural pine-tree extract; cleanable with solvent or saponifying remover), water-soluble (organic materials/glycol bases; many cleaning-agent options), and no-clean (leaves only small amounts of inert residue; saves cleaning cost/floor space but needs a very clean assembly environment, sometimes inert reflow atmosphere). Halogen-free no-clean pastes (ROL0 per J-STD-004B) show trace chloride <0.05% in reflowed residue with no added halides. No-clean is most common globally; the US is noted as one place where water-soluble (mandatory-cleaning) paste remains common.
- **Named rheological properties**: Viscosity; Thixotropic index (ratio of at-rest to worked viscosity — squeegee shear drops viscosity for aperture flow, then it recovers at rest to resist post-print spreading); Slump (spreading after deposition — high slump risks bridging); Working life (time paste remains usable on a stencil); Tack (ability to hold a placed component; "tack life" = time exposed to atmosphere before tack degrades significantly); Response-to-pause (RTP) — variation in deposit volume as a function of print-pause time; large RTP variation causes end-of-line shorts/opens.
- **Storage**: standard guidance is refrigerated, airtight storage at 0–10 °C, warmed to room temperature before use; raw solder powder oxidizes on air exposure, so exposure should be minimized. Notes newer paste formulations stable at 26.5 °C for one year and at 40 °C for one month — an emerging alternative to strict refrigeration.
- **Evaluation/defects**: 50–90% of all circuit-board assembly defects result from printing-process issues (paste evaluation is accordingly critical). Common defects: excess solder/bridging, insufficient paste (incomplete circuits), and **Head-in-Pillow (HiP)** — incomplete coalescence between a BGA solder sphere and the reflowed paste deposit, visible as a separation at the interface; increased in frequency since the transition to lead-free soldering, often missed during inspection.
- **SPI vendors named**: inline 3D SPI systems — Delvitech (Switzerland), Sinic-Tek (China), Koh Young (Korea), GOEPEL electronic (Germany), CyberOptics (US), Parmi (Korea), Test Research Inc. (Taiwan); offline systems — VisionMaster Inc. (US), Sinic-Tek (China).

## Key Quotes
> "The main reason why evaluation of solder paste is necessary, is because 50–90% of all defects result from printing problems."

## Connections
- [[SolderPowderParticleSize]] — the full official Types 1–8 table here supersedes/completes the wiki's existing Type 3–6 coverage (previously sourced only from the O'Neil DOE paper, which tested T4/T5/T6).
- [[SolderPasteRheology]] — formal definitions of viscosity, thixotropic index, slump, working life, tack, and response-to-pause complement the empirical shear/extensional-viscosity characterization already in the wiki from the Intel rheology paper.
- [[FluxChemistry]] — the authoritative J-STD-004 rosin/water-soluble/no-clean classification underlying the informal vendor-blog comparison already ingested.
- [[PostReflowDefects]] — Head-in-Pillow is a distinct named defect from the Head-and-Pillow (HnP) BGA warpage-related defect already documented from the rheology/wetting source; likely the same phenomenon under overlapping naming (see Contradictions).
- [[SolderPasteInspection]] — named commercial SPI vendors and the general 3D-imaging/comparison-to-tolerance workflow.
- [[StorageHandling]] — canonical 0-10 °C refrigerated storage figure.

## Contradictions
- **Terminology note, not a real contradiction**: this article's "Head-in-Pillow (HiP)" defect — incomplete BGA sphere/paste coalescence from a visible interface separation — describes essentially the same failure mode as "Head-and-Pillow (HnP)" already documented in [[WettingBehavior]] and [[PostReflowDefects]] from [[rehology-wetting-characterizations-flux-smta-pdf]] (package/socket warpage delaying edge-ball contact until paste's oxide-removal capacity has degraded). Both names are used interchangeably in industry literature; treated here as the same defect under two common names, not a factual disagreement.
- **Storage temperature**: this article's 0–10 °C standard refrigeration figure is consistent with [[solder-paste-storage-handling-best-practices-indium-corporation]]'s refrigerate-until-use guidance, but that source doesn't state an explicit temperature — no conflict, just complementary specificity.
