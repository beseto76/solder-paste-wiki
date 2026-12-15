# Wiki Log

Append-only chronological record of all operations.

Format: `## [YYYY-MM-DD] <operation> | <title>`

Parse recent entries: `grep "^## \[" wiki/log.md | tail -10`

---

## [2026-08-14] health | Wiki health check
- Ran `tools/health.py`: 0 empty files, index in sync, log coverage OK (wiki had 0 source pages at the time).

## [2026-08-14] ingest | Low Temperature Reflow of Antioxidant Multicomponent Solder Paste on Copper Substrates
- Added `wiki/sources/1-s2-0-s2238785425015303-main-pdf.md`.
- Created concepts: `SolderPaste`, `IntermetallicCompounds`, `ReflowSoldering`.
- Updated `wiki/index.md` and `wiki/overview.md`.
- No contradictions with existing content (first source).

## [2026-08-14] ingest | The Solder Paste Printing Process: Critical Parameters, Defect Scenarios, Specifications, and Cost Reduction
- Added `wiki/sources/43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-.md`.
- Created concepts: `StencilPrinting`, `SolderPasteInspection`, `PostReflowDefects`. Updated `SolderPaste` with new connections/sources.
- Updated `wiki/index.md` and `wiki/overview.md`.
- No contradictions with existing content; flagged a scope note in the source page that this study's null result for volume→tombstone/open causality is dataset-specific and should be checked against later IPC defect sources.

## [2026-08-14] ingest | Study on the Reliability of Sn–Bi Composite Solder Pastes with Thermosetting Epoxy under Thermal Cycling and Humidity Treatment
- Added `wiki/sources/crystals-11-00733-pdf.md`.
- Created concept: `ReliabilityTesting`. Updated `SolderPaste` and `IntermetallicCompounds` with new connections/sources.
- Updated `wiki/index.md` and `wiki/overview.md` (added cross-source pattern on low-temperature solder reliability tradeoffs).
- No contradictions found; consistent with [[1-s2-0-s2238785425015303-main-pdf]]'s framing of Sn-Bi brittleness.

## [2026-08-14] ingest | The Impact of Reduced Solder Alloy Powder Size on Solder Paste Print Performance
- Added `wiki/sources/e39-s05-03-timothy-o-neil-pdf.md`.
- Created concept: `SolderPowderParticleSize`. Updated `StencilPrinting`, `SolderPasteInspection`, `SolderPaste` with new connections/sources.
- Updated `wiki/index.md` and `wiki/overview.md`.
- No contradictions; noted complementary (not conflicting) mechanism with [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]] on SMD/NSMD volume differences — that source found a measurement artifact, this source adds a real gasketing effect. Both recorded in `SolderPasteInspection`.

## [2026-08-14] ingest | The Solder Paste Printing Process (Operator Training)
- Added `wiki/sources/ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots.md`.
- Updated `StencilPrinting`, `SolderPaste`, `SolderPasteInspection` with new connections/sources.
- Updated `wiki/index.md` and `wiki/overview.md`.
- Flagged two issues in the source page: (1) despite its filename, this source contains no IPC-610 defect-classification content — just brief mentions of bridging/insufficient-paste; (2) it describes leaded (Sn-Pb) solder paste, contrasting with the lead-free systems (SAC, Sn-Bi, SnBiInZnAg) in other ingested sources — flagged as a legacy/RoHS-exempt context difference, not an error.

## [2026-08-14] ingest | Surface Mount Component Placement (Pick-and-Place) Process and Troubleshooting (Operator Training)
- Added `wiki/sources/ipc-smt-pick-and-place-process-and-troubleshooting.md`.
- Created concept: `PickAndPlace`. Updated `StencilPrinting` and `PostReflowDefects` with new connections/sources.
- Updated `wiki/index.md` and `wiki/overview.md`.
- No contradictions; fills the pick-and-place gap the overview had flagged as missing. Unlike the printing-process source, this one's "troubleshooting" filename claim is accurate — it contains a genuine troubleshooting table.

## [2026-08-14] ingest | Rheology and Wetting Characterizations of Flux and Solder Paste for BGA Packages
- Added `wiki/sources/rehology-wetting-characterizations-flux-smta-pdf.md`.
- Created concepts: `SolderPasteRheology`, `WettingBehavior`. Updated `PostReflowDefects`, `IntermetallicCompounds`, `SolderPaste`, `StencilPrinting` with new connections/sources.
- Updated `wiki/index.md` and `wiki/overview.md` (all 7 queued raw/ sources now ingested).
- No contradictions; noted a terminology nuance for future ingests — this source's "paste aging" (pre-reflow wettability degradation) is a different phenomenon from the post-joint reliability "aging" (thermal cycling/humidity) in [[crystals-11-00733-pdf]], both sharing the word "aging" but acting at different lifecycle stages.

## [2026-08-14] graph | Knowledge graph rebuilt
- `tools/build_graph.py --open` failed (missing `networkx` and `litellm` dependencies); built manually per fallback instructions.
- 19 nodes (7 sources, 11 concepts, 1 synthesis), 104 EXTRACTED edges (from `[[wikilinks]]`, all resolve — 0 broken), 5 INFERRED co-citation edges (source pairs sharing 2+ common concept links, not yet directly linked).
- Wrote `graph/graph.json` and `graph/graph.html` (self-contained interactive vis.js page, dark-theme, searchable, click-to-inspect sidebar).

## [2026-08-14] lint | Full lint pass (post-graph)
- Checked orphan pages, broken links, missing entity pages, contradictions, staleness, and data gaps across all 19 wiki pages.
- Findings: 1 informational orphan (`overview.md`, expected), 0 broken links, 1 candidate missing entity page (IPC standards), 0 new contradictions, 0 stale pages, 6 data gaps identified.
- Saved report to `wiki/lint-report.md`.

## [2026-08-14] query | Key Factors in the Stencil Printing Process
- Answered "what are the key factors in stencil printing process?" by synthesizing [[StencilPrinting]], [[SolderPasteInspection]], [[SolderPasteRheology]], [[SolderPowderParticleSize]], [[PostReflowDefects]], and their source pages.
- Saved answer to `wiki/syntheses/key-factors-stencil-printing.md`.

## [2026-08-14] graph | Knowledge graph rebuilt
- `tools/build_graph.py --open` still failed (missing `litellm` for semantic inference); rebuilt manually per fallback instructions, now including `wiki/syntheses/`.
- 20 nodes (7 sources, 11 concepts, 1 synthesis, 1 overview), 113 EXTRACTED edges (0 broken), 5 INFERRED co-citation edges.
- Excluded `wiki/lint-report.md` from the node set (report artifact, not a content page) — its literal backtick-quoted "`[[wikilinks]]`" text had produced a spurious broken-link false positive on the first rebuild attempt.
- Rewrote `graph/graph.json` and re-embedded fresh data into `graph/graph.html`.

## [2026-09-16] ingest | Differences Between Lead-Free and Leaded Solder Paste in SMT Manufacturing
- Added `wiki/sources/differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing.md`.
- Created concept `RoHS`. Updated `SolderPaste` with lead-free/leaded comparison detail and new connections/sources.
- Updated `wiki/index.md` and `wiki/overview.md`.
- No contradictions; noted a framing difference (vendor-blog overview vs. peer-reviewed reliability studies) around lead-free brittleness claims, not a factual conflict.

## [2026-09-16] ingest | Differences Between Water-Soluble and No-Clean Solder Paste
- Added `wiki/sources/differences-between-water-soluble-and-no-clean-solder-paste.md`.
- Created concept `FluxChemistry`. Updated `SolderPaste` and `RoHS` with new connections/sources.
- Updated `wiki/index.md` and `wiki/overview.md`.
- No contradictions; adds a new flux-chemistry axis not previously covered in depth.

## [2026-09-16] ingest | Kester SAC305 Technical Data Sheet
- Added `wiki/sources/kester-sac305.md`.
- Created entity `Kester`. Updated `SolderPaste` with new connections/sources.
- Updated `wiki/index.md` and `wiki/overview.md`.
- No contradictions; flagged a scope note (this source concerns wave-soldering solder bar, not stencil-printed paste) in the source page and overview, paralleling the earlier IPC-610-filename scope note.

## [2026-09-16] ingest | Solder Paste Inspection (SPI): A Complete Guide to Process Control in SMT Assembly
- Added `wiki/sources/solder-paste-inspection-spi-a-complete-guide-to-process-control-in-smt-assembly.md`.
- Updated `SolderPasteInspection` and `PostReflowDefects` with new connections/sources.
- Updated `wiki/index.md` and `wiki/overview.md`.
- No contradictions; corroborates existing "50-70% of defects from printing" estimate. Flagged that the source's data-parameter table is truncated mid-scrape.

## [2026-09-16] ingest | Solder Paste Storage & Handling: Best Practices (Indium Corporation)
- Added `wiki/sources/solder-paste-storage-handling-best-practices-indium-corporation.md`.
- Created concept `StorageHandling` and entity `IndiumCorporation`. Updated `SolderPaste` and `SolderPasteRheology` with new connections/sources.
- Updated `wiki/index.md` and `wiki/overview.md`.
- No contradictions; conditioning-time figure (2-3h) is consistent with the existing operator-training source's 3-4h estimate given different container sizes.

## [2026-09-16] ingest | Solder Paste: Type 3 vs Type 4 vs Type 5 (PCBCart)
- Added `wiki/sources/solder-paste-type-3-vs-type-4-vs-type-5-pcbcart.md`.
- Updated `SolderPowderParticleSize`, `FluxChemistry`, and `StorageHandling` with new connections/sources.
- Updated `wiki/index.md` and `wiki/overview.md`.
- Flagged one ambiguity (not a firm contradiction): this source's "20-25°C/40-60% RH for optimum... shelf life" guidance sits in tension with the refrigerated-storage consensus elsewhere; likely describes print-room ambient conditions rather than cold storage, but the source doesn't disambiguate. Recorded in the source page, `StorageHandling`, and `wiki/overview.md`'s open questions.

## [2026-09-16] ingest | Solder Paste (Wikipedia)
- Added `wiki/sources/solder-paste-wikipedia.md`.
- Updated `SolderPowderParticleSize` (full J-STD-005 Types 1-8 table), `SolderPasteRheology` (named properties), `FluxChemistry`, `PostReflowDefects` (Head-in-Pillow), `SolderPasteInspection` (SPI vendors), `RoHS`, and `StorageHandling` with new content/connections/sources.
- Created entity `IPC` (standards body reference consolidation, previously flagged missing by the 2026-08-14 lint pass).
- Updated `wiki/index.md` and `wiki/overview.md`.
- No hard contradictions. Noted a terminology nuance: this source's "Head-in-Pillow (HiP)" defect is very likely the same phenomenon as the existing wiki's "Head-and-Pillow (HnP)" (from the rheology/wetting source) under a different common name — documented as such, not treated as conflicting.

## [2026-09-16] ingest | Solder Paste: Working With Fine Pitch Components and Their Application
- Added `wiki/sources/solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb.md`.
- Created entity `JEDEC`. Updated `SolderPowderParticleSize`, `StencilPrinting`, `PostReflowDefects`, and `IPC` with new connections/sources.
- Updated `wiki/index.md` and `wiki/overview.md`.
- No contradictions; Type 4/5 pitch ranges consistent with the PCBCart source within normal rounding.

## [2026-09-16] ingest | Troubleshooting Reflow Soldering Defects: A Practical Guide for Engineers
- Added `wiki/sources/troubleshooting-reflow-soldering-defects-a-practical-guide-for-engineers-allpcb.md`.
- Updated `PostReflowDefects` with new connections/sources (solder balling naming).
- Updated `wiki/index.md` and `wiki/overview.md`.
- No contradictions; flagged a data-quality issue — this source's cause/solution bullet lists were not captured by the raw scrape, leaving only defect names and generic framing. Recorded as an open gap in `wiki/overview.md`.

## [2026-09-16] query | Major Defects by Process Stage and Their Solder-Paste Root Causes
- Answered "what are the major defects per each process and their root causes coming from solder paste?" by synthesizing [[PostReflowDefects]], [[StencilPrinting]], [[SolderPasteInspection]], [[SolderPasteRheology]], [[WettingBehavior]], [[SolderPowderParticleSize]], [[IntermetallicCompounds]], [[PickAndPlace]], [[SolderPaste]], [[StorageHandling]], [[FluxChemistry]], and 8 source pages.
- Organized by process stage (stencil printing, SPI, pick-and-place, reflow), distinguishing paste-material root causes from non-paste causes (e.g. pick-and-place feeder-loading errors).
- Saved answer to `wiki/syntheses/defects-by-process-root-causes.md`.

## [2026-09-19] ingest | Batch of 33 sources — jetting, flux/J-STD-004, powder size, Sn-Bi, EU PFAS
- User ran `/wiki-ingest` with no path and chose "all 33 pending files" (raw/ had 49 files, 16 already ingested).
- Added 33 source pages in `wiki/sources/`:
  - Jetting/dispensing/fine powder (10): `precision-jetting-of-solder-paste-...-imapsource-proceeding`, `the-perfect-solder-paste-mycronic`, `solder-paste-jetting-and-jet-printing-solution-essemtec-ag`, `solder-paste-jetting-essemtec-sinerji-grup`, `the-benefits-of-an-all-in-one-solution-...`, `indium-corporations-new-type-6-jetting-solder-paste-hits-market`, `j8-no-clean-jetting-solder-paste`, `dispensing-jetprinting-solder-paste-mbo`, `jet-printing-dispensing-solder-paste-solutions-inventec-...`, `optimizing-type-7-solder-paste-formulation-...`.
  - Flux/J-STD-004 (8): `back-to-the-basics-flux-mte-solutions-inc`, `choosing-the-correct-flux-types-...`, `flux-classification-part-1-...-eptac`, `how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb`, `how-to-select-solder-paste-flux-pcbcart`, `j-std-004b-cored-solder-flux-...`, `the-ipc-j-std-004-defines-solder-flux-classification-...`, `what-a-j-std-004-classification-of-or-means-...`.
  - Powder size/fundamentals (5): `solder-paste-type-3-vs-type-4-vs-type-5`, `solder-powder-types-3-4-5-6-7-indium-corporation`, `understanding-solder-paste-powder-sizes`, `what-is-solder-paste-koki-company-limited`, `solder-paste-sierra-circuits`.
  - Sn-Bi (2): `improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in`, `low-melting-temperature-sn-bi-solder-...` (abstract only in raw file).
  - EU PFAS (7): `2025-pfas-regulations-a-year-of-rapid-change-in-europe`, `eu-pfas-ban-update-echa-...`, `eu-pfas-restrictions-key-deadlines-...`, `last-updated-february-2025-chem-trust`, `pfas-eu-regulation-2025-2026-...`, `pfas-regulation-in-the-eu-what-companies-need-to-know-now-integritynext`, `pfas-restrictions-advance-as-eu-regulatory-framework-takes-shape`.
  - Uncited synthesis (1): `deep-research-report-advanced-solder-paste-technology-...`.
- Created concepts: `SolderPasteJetting`, `FluxClassification`, `LowTemperatureSolder`, `PFASRegulation`.
- Created entities: `Essemtec`, `Mycronic`, `AIMSolder`, `ECHA`.
- Updated concepts: `FluxChemistry` (corrected: J-STD-004 classifies by composition/activity/halide, not by residue), `SolderPowderParticleSize`, `StencilPrinting`, `SolderPasteRheology`, `SolderPasteInspection`, `PickAndPlace`, `PostReflowDefects`, `StorageHandling`, `SolderPaste`, `RoHS`; entities `IPC`, `IndiumCorporation`.
- Updated `wiki/index.md` and `wiki/overview.md` (third-batch section, contradictions list, new open questions).
- Contradictions flagged: IPC-A-610 vs. J-STD-001D flux rule; halide-band/activity conflation; OR = water-soluble shorthand; five- vs. six-ball rule; Types 1–8 vs. 1–10; T5 surface area +75% vs. 1.9×; Essemtec 1.46M vs. 1.1M dots/h; Mycronic minimum dot size across machine generations; universal PFAS ban adoption 2027–28 vs. 2029–30; PFHxA non-clothing textile date; storage warm-up 4–6 h vs. 2–4 h.
- Quality notes: 7 PFAS sources are off-domain (none mentions solder paste/flux); the deep-research report has no traceable citations and is used for structure only; the Sn-Bi review raw file contains only the abstract; several raw files are truncated or mostly boilerplate.

## [2026-09-19] ingest | 2025 PFAS Regulations: A Year of Rapid Change in Europe (Eurofins)
- Added `wiki/sources/2025-pfas-regulations-a-year-of-rapid-change-in-europe.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | EU PFAS Ban Update: ECHA to Restrict PFAS under EU REACH (GreenSoft Technology)
- Added `wiki/sources/eu-pfas-ban-update-echa-to-restrict-pfas-under-eu-reach-greensoft-technology.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | EU PFAS Restrictions: Key Deadlines, Testing Standards (Topumbrella)
- Added `wiki/sources/eu-pfas-restrictions-key-deadlines-testing-standards-and-topumbrella-s-compliance-advantage.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | UK/EU Differences in Regulatory Controls on PFAS (CHEM Trust, Feb 2025)
- Added `wiki/sources/last-updated-february-2025-chem-trust.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | PFAS EU Regulation 2025–2026: What Companies Need to Do (MSDS-Europe)
- Added `wiki/sources/pfas-eu-regulation-2025-2026-what-companies-need-to-do-msds-europe.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | PFAS Regulation in the EU: What Companies Need to Know Now (IntegrityNext)
- Added `wiki/sources/pfas-regulation-in-the-eu-what-companies-need-to-know-now-integritynext.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | PFAS Restrictions Advance as EU Regulatory Framework Takes Shape (Keller & Heckman)
- Added `wiki/sources/pfas-restrictions-advance-as-eu-regulatory-framework-takes-shape.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Precision Jetting of Solder Paste – A Versatile Tool for Small Volume Production (Fraunhofer IZM)
- Added `wiki/sources/precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Solder Paste Perfection at Jet Speed (Mycronic)
- Added `wiki/sources/the-perfect-solder-paste-mycronic.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Solder Paste Jetting and Jet Printing Solution (Essemtec AG)
- Added `wiki/sources/solder-paste-jetting-and-jet-printing-solution-essemtec-ag.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Solder Paste Jetting – Essemtec (Sinerji Grup)
- Added `wiki/sources/solder-paste-jetting-essemtec-sinerji-grup.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | The Benefits of an All-in-One Solution: Pick and Place, Jet Printer and Glue Jetter in One Machine (Essemtec White Paper)
- Added `wiki/sources/the-benefits-of-an-all-in-one-solution-pick-and-place-jet-printer-and-glue-jetter-in-one-machine-for.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Indium Corporation's New Type 6 Jetting Solder Paste Hits Market (PicoShot NC-6M)
- Added `wiki/sources/indium-corporations-new-type-6-jetting-solder-paste-hits-market.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | J8 No Clean Jetting Solder Paste (AIM Solder)
- Added `wiki/sources/j8-no-clean-jetting-solder-paste.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Solder Paste Dispensing / Jetprinting Process (MBO)
- Added `wiki/sources/dispensing-jetprinting-solder-paste-mbo.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Jet Printing & Dispensing Solder Paste Solutions (Inventec Performance Chemicals)
- Added `wiki/sources/jet-printing-dispensing-solder-paste-solutions-inventec-performance-chemicals.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Optimizing Type 7 Solder Paste Formulation and Compatibility with Assembly Technology for Sub-75µm SiP Applications
- Added `wiki/sources/optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Back to the Basics: Flux (MTE Solutions)
- Added `wiki/sources/back-to-the-basics-flux-mte-solutions-inc.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Choosing the Correct Flux – Types and Their Advantages/Disadvantages (Selective Soldering Academy, Technical Article 301)
- Added `wiki/sources/choosing-the-correct-flux-types-and-their-advantages-disadvantages.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Flux Classification – Part 1: Interpretation of J-STD-001 and J-STD-004 Regarding Fluxes (EPTAC)
- Added `wiki/sources/flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | What Is the Best Flux for Soldering Electronics? Quick Selection Guide (JLCPCB)
- Added `wiki/sources/how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | How to Select Solder Paste Flux? (PCBCart)
- Added `wiki/sources/how-to-select-solder-paste-flux-pcbcart.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | J-STD-004B: Cored Solder Flux Q&A (Warton Solder Products)
- Added `wiki/sources/j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | AIM Solder Facebook Video Post: J-STD-004 Flux Classification (and Related AIM Tips)
- Added `wiki/sources/the-ipc-j-std-004-defines-solder-flux-classification-by-applying-several-different-test-results-to-a.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | What a J-STD-004 Classification of "OR" Means and What It Doesn't Mean (Indium Corporation)
- Added `wiki/sources/what-a-j-std-004-classification-of-or-means-and-what-it-doesn-t-mean.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Solder Paste: Type 3 vs. Type 4 vs. Type 5 (FCT Solder)
- Added `wiki/sources/solder-paste-type-3-vs-type-4-vs-type-5.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Solder Powder Types 3 4 5 6 7… (Indium Corporation blog, 2010)
- Added `wiki/sources/solder-powder-types-3-4-5-6-7-indium-corporation.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Understanding Solder Paste Powder Sizes (AIM Solder)
- Added `wiki/sources/understanding-solder-paste-powder-sizes.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | What is Solder Paste? (KOKI Company Limited)
- Added `wiki/sources/what-is-solder-paste-koki-company-limited.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Solder Paste (Sierra Circuits Knowledge Base)
- Added `wiki/sources/solder-paste-sierra-circuits.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Improvement of Sn-Bi Low-Temperature Solder Paste by Adding Ag and In (Shenzhen Fitech)
- Added `wiki/sources/improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Low Melting Temperature Sn-Bi Solder: Effect of Alloying and Nanoparticle Addition (Kang, Rajendran & Jung, Metals 2021)
- Added `wiki/sources/low-melting-temperature-sn-bi-solder-effect-of-alloying-and-nanoparticle-addition-on-the-microstruct.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] ingest | Advanced Solder Paste Technology: Powder Metallurgy, Chemical Classification, Rheological Jetting, and Regulatory Dynamics (Deep-Research Report)
- Added `wiki/sources/deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo.md` (part of the 33-source batch; see batch entry above for concepts/entities updated).

## [2026-09-19] health | Removed EU PFAS cluster (user request)
- Deleted 7 source pages (Eurofins, GreenSoft, Topumbrella, CHEM Trust, MSDS-Europe, IntegrityNext, Keller & Heckman), concept `PFASRegulation` and entity `ECHA`; the 2026-09-19 ingest entries above for those 7 sources are historical and no longer have pages.
- Removed PFAS references from `index.md`, `overview.md`, `FluxChemistry`, `RoHS`, `SolderPaste`, and the deep-research source page (its own PFAS section is now noted as out of scope).
- The 7 raw files in `raw/` were left untouched (raw is immutable per CLAUDE.md).

## [2026-09-27] query | Flux: removing existing oxide vs. preventing new oxide
- Saved answer as `wiki/syntheses/flux-oxide-removal-vs-prevention.md`; added to `index.md` under Syntheses.
- General reaction chemistry (carboxylate/halide salt formation, formic-acid reduction, N₂ reflow) is flagged in the page as not yet supported by an ingested source.

## [2026-10-03] query | BGA area ratio check: Type 3 vs. Type 4 vs. stencil change
- Saved answer as `wiki/syntheses/bga-area-ratio-powder-type-stencil.md`; added to `index.md` under Syntheses.
- Customer case: 0.23 mm round BGA apertures, 0.1 mm stencil -> AR 0.575 (< 0.66). Recommendation: Type 4 plus a 0.08 mm stencil or step-down (AR 0.72); nano-coating as a stopgap.
- Volume-vs-release trade-off and the 0.4 mm pitch assumption are flagged in the page as engineering judgment, not sourced.

## [2026-10-03] query | Flux activity classification: copper mirror and corrosion tests
- Saved answer as `wiki/syntheses/flux-activity-copper-mirror-corrosion-tests.md`; added to `index.md` under Syntheses.
- Procedure details (film thickness, 24 h / 40 °C-93% RH-10 day conditions, worst-result rule, corrosion test) are flagged in the page as general knowledge, not yet supported by an ingested source; recommends ingesting IPC-TM-650 2.3.32 / 2.6.15 and J-STD-004B.
- Halide "0" threshold conflict (<0.05% vs 0.0%) recorded as open.

## [2026-10-03] query | ROL0 vs. ROL1: decoding the J-STD-004 flux designator
- Saved answer as `wiki/syntheses/rol0-vs-rol1-flux-designator.md`; added to `index.md` under Syntheses. Cross-linked with `flux-activity-copper-mirror-corrosion-tests`.
- Incorporates the later correction: L0 halide threshold shown as <0.05% vs 0.0% (open conflict) rather than a flat 0.0%.
- IEC 61249-2-21 halogen-free limits flagged in the page as general knowledge, not yet supported by an ingested source.

## [2026-10-04] query | Why ORL0 doesn't mean water-washable
- Saved answer as `wiki/syntheses/orl0-not-water-washable.md`; added to `index.md` under Syntheses. Cross-linked to `rol0-vs-rol1-flux-designator` and `flux-activity-copper-mirror-corrosion-tests`.
- Saponifier cleaning of rosin residue and wash access under low-standoff parts flagged in the page as general knowledge, not yet supported by an ingested source.

## [2026-10-04] query | Clarify NSMD vs. SMD pad-definition line in key-factors-stencil-printing
- Expanded the "Pad definition" bullet in `wiki/syntheses/key-factors-stencil-printing.md` into plain-language sub-points: NSMD/SMD definitions, 1:1 aperture:pad ratio, gasketing, pump-out, why each pad type gives the volume it does, the smaller-aperture fix, and the separate SPI artifact.
- The trench-and-seal geometry is flagged in the page as an explanation of the O'Neil finding, not stated in that source.
- Applied the same clarification (shorter form) to `wiki/concepts/StencilPrinting.md`, linking to the synthesis for the full version; added Sierra Circuits to the synthesis's sources list.

## [2026-10-04] query | Clarify paste rheology line (non-Newtonian, low/high shear) in key-factors-stencil-printing
- Expanded the "Paste rheology" bullet in `wiki/syntheses/key-factors-stencil-printing.md` into plain language: viscosity, shear and shear rate (with sourced process shear-rate ranges), Newtonian vs. non-Newtonian, thixotropic index, the low-shear stringing/bridging window with the 10 vs. 1 mm/s release-speed result, and why parallel-plate rheometers under-read at high shear.
- Added `solder-paste-wikipedia` and the precision-jetting source to the page's sources. Toothpaste analogy and rheometer mechanics flagged as general explanation.
- Contradiction found: `defects-by-process-root-causes` attributed stringing to excessive *high*-shear-rate viscosity, while the SMTA source and `SolderPasteRheology` attribute it to too-high *low*-shear viscosity. **Resolved** in favour of the source: corrected the Stringing row in `defects-by-process-root-causes` (with a dated correction note).
- Applied the same plain-language treatment to `wiki/concepts/SolderPasteRheology.md` (new "Plain-language basics" section; expanded low-shear window, high-shear measurement, and break-time bullets).

## [2026-10-05] query | Field-case lessons: 0201 tombstoning, cold-paste condensation, ROL1 vs. RoHS
- Saved three syntheses from a Socratic training session: `wiki/syntheses/0201-tombstoning-diagnosis.md`, `wiki/syntheses/cold-paste-condensation-solder-balling.md`, `wiki/syntheses/rol1-halides-vs-rohs.md`; added all three to `index.md`. Cross-linked from `PostReflowDefects`, `StorageHandling`, `RoHS` and `FluxChemistry`.
- **Contradiction resolved:** `RoHS` and `FluxChemistry` said halogen-free (ROL0) flux "aligns with RoHS." RoHS does not restrict flux halides; corrected both with dated notes.
- **Contradiction noted:** `PostReflowDefects` attributes tombstoning to pad volume difference, while the Huang et al. production study found tombstoning poorly explained by volume. The tombstoning synthesis treats volume imbalance and heating imbalance as separate inputs.
- **Session figure corrected:** the session answer cited 4–8 h paste warm-up; ingested sources give 2–6 h (container-size dependent). The synthesis uses the sourced range.
- Flagged as general knowledge, not yet sourced: the full RoHS ten-substance list, IEC 61249-2-21 limits, steam-spatter and activator-budget mechanisms, lifted-end predictions for copper/oven patterns, and the ~5,000-placements-per-leg estimate.
- Also published the lessons as a slide deck (claude.ai artifact "Solder Paste Field Cases").

## [2026-10-17] graph | Knowledge graph rebuilt

77 nodes, 497 edges (497 extracted, 0 inferred).

## [2026-10-17] report | Graph health report generated

77 nodes analyzed.

## [2026-10-17] graph | Knowledge graph rebuilt
- 77 nodes, 497 EXTRACTED edges (683 before dedup), 5 Louvain communities, 0 orphans, 0 phantom hubs.
- Inference pass skipped (--no-infer): litellm not installed. Run with PYTHONUTF8=1 on Windows.

## [2026-10-24] ingest | Low-temperature solder reliability batch (5 sources)
- Searched for sources on Sn-Bi drop shock, bend testing and hybrid SAC/Sn-Bi joints; saved five to `raw/` and ingested them:
  - Sn-Bi Low-Temperature Homogeneous Solder Joint Microstructure, Reliability and Failure Mechanism (Intel, 2020)
  - Drop/Shock Behavior of Low Temperature Solder BGA (Auburn / Universal Instruments; summary page only)
  - Properties of Mixing SAC Solder Alloys with Bismuth-Containing Solder Alloys (RIT, SMTA Journal)
  - The Effect of Thermal Cycling Profile on Thermal Fatigue Performance (iNEMI LTSPR, SMTAI 2023)
  - Low-Temperature Solder Paste: A Practical Sn-Bi Guide (JLCPCB, vendor blog)
- Created: `concepts/HybridSolderJoints.md`, `entities/iNEMI.md`, `entities/Intel.md`, five source pages.
- Updated: `LowTemperatureSolder` (rewritten), `ReliabilityTesting`, `ReflowSoldering`, `PostReflowDefects`, `index.md`, `overview.md`.
- **Contradiction:** the deep-research report's unverified claim that hybrid systems reach SAC305-level drop shock conflicts with Intel's data, where hybrid joints were the weakest drop construction.
- **Nuance recorded:** plain Sn-58Bi is fatigue-limited ([[crystals-11-00733-pdf]]), but enhanced LTS alloys matched SAC305 in iNEMI thermal cycling. Drop, not fatigue, is the main Bi weakness.
- **Gaps:** no Sn-Bi bend-test source found; Intel result tables are images; Auburn paper is summary-only.

## [2026-10-24] ingest | Sn-Bi Low-Temperature Homogeneous Solder Joint Microstructure, Reliability and Failure Mechanism (Intel)
- Part of the low-temperature solder reliability batch above; source page `wiki/sources/sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism.md`.

## [2026-10-24] ingest | Drop/Shock Behavior of Low Temperature Solder BGA (Auburn / Universal Instruments)
- Part of the low-temperature solder reliability batch above; source page `wiki/sources/drop-shock-behavior-of-low-temperature-solder-bga.md`.

## [2026-10-24] ingest | Properties of Mixing SAC Solder Alloys with Bismuth-Containing Solder Alloys for a Low Reflow Temperature Process (RIT)
- Part of the low-temperature solder reliability batch above; source page `wiki/sources/properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process.md`.

## [2026-10-24] ingest | The Effect of Thermal Cycling Profile on Thermal Fatigue Performance of an 84-Pin Thin Core BGA with Hybrid, Homogeneous, and Resin Reinforced Low Temperature Solder Interconnects (iNEMI LTSPR)
- Part of the low-temperature solder reliability batch above; source page `wiki/sources/the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi.md`.

## [2026-10-24] ingest | Low-Temperature Solder Paste: A Practical Sn-Bi Guide (JLCPCB)
- Part of the low-temperature solder reliability batch above; source page `wiki/sources/low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb.md`.

## [2026-10-24] query | Why Sn42Bi58 is not a drop-in for SAC305 on a thin laptop board
- Saved `wiki/syntheses/snbi-laptop-not-drop-in.md` from the Socratic field-case session, now cited to the 2026-10-24 low-temperature solder batch. Added to `index.md`; cross-linked from `LowTemperatureSolder` and `HybridSolderJoints`.
- **Session answer corrected:** the original answer listed long-term power cycling as a main laptop risk. Per iNEMI, enhanced LTS alloys match SAC305 in thermal cycling; the synthesis names drop and flex as the real risks.
- Flagged as unsourced in the page: the 0.87 vs. 0.73 homologous-temperature figures (calculated) and the board-flex argument (no Sn-Bi bend-test source yet).

## [2026-10-24] query | Diagnosing 0.5 mm QFP bridging that worsens over the shift
- Saved `wiki/syntheses/qfp-bridging-shift-drift.md` from the Socratic field-case session (six questions: first questions, slump diagnosis, 28 °C room, push-back, lab comparison, line actions). Added to `index.md`; cross-linked from `PostReflowDefects` and the laptop SnBi synthesis.
- **Session answer refined:** the first-round questions proposed under-stencil smear as a candidate; the clean-SPI result eliminates it, and the synthesis says so.
- Flagged as general knowledge, not yet sourced: cold vs. hot slump, thixotropic breakdown under continuous working, standard slump-test conditions, and the 2–3 h replenishment interval.

## [2026-10-24] graph | Knowledge graph rebuilt

87 nodes, 582 edges (582 extracted, 0 inferred).

## [2026-10-24] graph | Knowledge graph rebuilt
- 87 nodes, 582 EXTRACTED edges (802 before dedup); inference pass skipped (--no-infer, litellm not installed).
- First run without the `PYTHONUTF8=1` workaround: `build_graph.py` now writes `graph.json` as UTF-8 explicitly.

## [2026-10-24] query | Laptop SnBi case: four follow-up questions
- Added section 4 to `wiki/syntheses/snbi-laptop-not-drop-in.md`: (a) non-collapsing SAC ball → head-in-pillow/NWO and the paste-volume floor and ceiling; (b) CPU hot spot at 95 °C = 0.89 homologous → creep, Bi coarsening, creep-fatigue; (c) indium has a window (~1.5%), not "more is better"; (d) SnPb terminations + Bi → ~95 °C ternary eutectic.
- **Correction:** the page said drop and flex were "the real risks, not power cycling." Revised: cycling is covered by iNEMI data, but sustained high-temperature dwell (creep) near the CPU is a separate, untested risk. Recommendations now include a long hot-dwell qualification.
- Flagged as unsourced: homologous-temperature figures (calculated), creep onset ~0.5 Tm, heatsink clamp load, grain-boundary segregation of the ternary, corner overprint/step-stencil advice. New gaps: no SnBi creep data; no In melting-point-depression figure.

## [2026-11-21] query | Flux designator coaching session (ORL0, activity level, halides)
- Updated `wiki/syntheses/orl0-not-water-washable.md`: volatile vs. non-volatile portion; OR assigned by elimination when rosin/resin is small; class set on the flux as supplied, not the post-reflow residue; why water-soluble residue *can* vs. *must* come off, and why it has no rosin; the QE aqueous-wash email variant.
- Updated `wiki/syntheses/flux-activity-copper-mirror-corrosion-tests.md`: the activity letter is earned by test results, not recipe; use "activity level," not "activator level."
- Updated `wiki/syntheses/rol0-vs-rol1-flux-designator.md`: halogen vs. halide; why the heated method (004B Am. 1, 2011) catches bound halogens; 004A (2004) row added; scenario A (J-STD-001 CM switching to ORL1) and scenario B (2005 competitor ROL0 = J-STD-004A, before the heated method).
- Updated `FluxClassification` and `FluxChemistry` with matching short notes.
- **Corrections:** (1) `flux-oxide-removal-vs-prevention` called water-soluble activators "strong organic acids" (per JLCPCB); now "organic acids and amine compounds," with a customer-wording note. (2) `orl0-not-water-washable` said every no-clean residue seals in its activators; that only holds where there's enough rosin/resin, and low-residue OR no-cleans have little. (3) `rol0-vs-rol1-flux-designator` called 004B "current"; now "latest covered by an ingested source (2020)."
- Flagged as unsourced: which constituent dominates a given low-residue paste, castor-oil thixotropes' water repellency, hygroscopic residue, the no-rosin-layer reliance on activator decomposition (inference), and the cost-of-ownership framing.

## [2026-11-21] query | Field-case coaching, part 2 (area ratio, paste handling, HiP/NWO, halogen-free vs. RoHS)
- `bga-area-ratio-powder-type-stencil` section 4: 0.25 mm / 0.4 mm-pitch / 0.1 mm case (AR 0.625). Type 3 passes five-ball and fails six-ball; the web shrinks from 150 to 136 um if the aperture is enlarged (bridging); a 0.08 mm step-down gives 0.78; powder and area ratio are linked; T4->T5 gains don't keep scaling.
- `cold-paste-condensation-solder-balling` section 6: what sets warm-up time; a re-refrigerated jar's full cycle (what escapes, what gets in); "why now?" checks (shipment, opening condition, lot/CoA, fridge log, humidity) before blaming the customer.
- New `wiki/syntheses/bga-corner-hip-vs-nwo.md`: signatures, mechanisms (warpage + paste activity / paste-ball adhesion), what to ask for. Added to index; linked from `PostReflowDefects` and `WettingBehavior`.
- `rol1-halides-vs-rohs` section 5: halogen-free buyer variant, precise PBB/PBDE wording, what to send (RoHS DoC, material declaration, REACH), how to handle the halogen-free request. `RoHS` concept got a one-line overlap note.
- **Corrections:** (1) `rol1-halides-vs-rohs` reply template offered "[ROL0 / halogen-free product]", which implied ROL0 = halogen-free; fixed. (2) Session answers, not wiki pages: "enlarge the aperture" was given without the 0.4 mm-pitch bridging limit, and the ball rule and area ratio were first treated as separate problems. Both are corrected in the synthesis.
- Flagged as unsourced: the PBDE bromine-fraction calculation, RoHS document names, medical-device exemptions, the headspace-condensation mechanism, step-stencil clearance, and warpage measurement.

## [2026-11-25] lint | External gap review of ROL0 vs. ROL1 content
- Reviewed `rol0-vs-rol1-gap-summary.md` (an outside review of a ROL0/ROL1 transcript) against `rol0-vs-rol1-flux-designator` and `rol1-halides-vs-rohs`. Most gaps map to the first page. Several wording items ("ten times the room", "strong cleaners", "surface insulation data", "seals most of it") appear only in the transcript, not in the wiki.
- `rol0-vs-rol1-flux-designator` corrections:
  - "0" changed from "none detected" to "below the 0-grade limit"
  - ROL0/ROL1 are the same code fields, not the same formulation
  - the activity tests rate residue risk, not soldering performance
  - migration needs voltage bias
  - rosin encapsulation is qualified
  - the medical claim is flagged
  - ROL0 isn't automatically more reliable, and no-clean isn't halide-free
  - a ROL0 alternative is a qualification candidate; deviation and engineering change are separate routes
  - the Nexus example is attributed to the source, which doesn't say the formulation was unchanged
  - the J-STD-001D revision and the laminate scope of IEC 61249-2-21 are flagged
- `rol1-halides-vs-rohs`: matching fixes to the §2 designator bullets and the IEC note in §3.
- Not verified: the full normative texts of J-STD-004 (latest revision) and J-STD-001 are still not ingested.

## [2026-12-06] ingest | Does Solder Particle Size Impact the Electrical Reliability of a No-Clean Solder Paste Flux Residue? (Indium, APEX 2016)
- Indium (Bastow), APEX 2016: theoretical surface area by powder type, salt formation not reduction, no SIR effect of powder size. Details in the review entry below.

## [2026-12-06] ingest | Behavior of Halide-Free Carboxylic Acid Based Flux (Vegunta et al., ECS 2012)
- ECS 2012 meeting abstract (LSU): CuO + 2RCOOH → Cu(RCOO)₂ + H₂O. Details in the review entry below.

## [2026-12-06] ingest | Effect of Flux Activator in Reflow Process Related Flux Residue on the Climatic Reliability of Surface-Mount Electronic Devices (DTU, 2023)
- DTU, J. Mater. Sci.: Mater. Electron. 2023 (open access): no-clean residue under 60 °C / 98% RH. Details in the review entry below.

## [2026-12-06] query | Outside review of flux-oxide-removal-vs-prevention
- Triggered by an outside rewrite of `flux-oxide-removal-vs-prevention` and its source list. Of seven cited sources, three were ingested; the rest added nothing new: Vianco's link was a ScienceDirect Topics page, Indium's "Back to the Basics" is already in the wiki as the MTE note, IEC 61190-1-3 was a catalogue page, and only the abstract of Wakeel et al. 2021 was readable.
- New sources: `does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium`, `behavior-of-halide-free-carboxylic-acid-based-flux-ecs-2012`, `effect-of-flux-activator-reflow-flux-residue-climatic-reliability-springer-2023` (raw copies in `raw/`).
- `flux-oxide-removal-vs-prevention` revised: salt formation (not reduction), the CuO equation and the fate of by-products in residue moved from "unsourced" to sourced; surface-area figures marked as geometric estimates (T4 1.21, T5 1.75); new no-clean residue subsection (PCBCart caveats, DTU humidity results, Indium's null SIR result); "Changes from review" section added. Still unsourced: the SnO equation, abietic acid, halide-release chemistry, reducing atmospheres and nitrogen.
- Updated `FluxChemistry` (reaction and residue section), `SolderPowderParticleSize` (surface-area method), `ReliabilityTesting` (flux-residue SIR and climatic tests), `IndiumCorporation`.
- **Contradictions:** resolved the +75% vs. 1.9× Type 5 surface-area conflict in `solder-paste-type-3-vs-type-4-vs-type-5` (both geometric; different assumed size). `back-to-the-basics-flux-mte-solutions-inc`'s "renders it inert" is qualified by the DTU humidity results. Wording difference noted: ECS puts carboxylate salts "on the surface", Indium says they dissolve into the flux.
- The reviewer's two "unverified" items were already sourced (20 s preheat: SMTA/Intel; 2011 heated halide test: J-STD-004B Am. 1).

## [2026-12-12] query | External fact-check of flux-activity-copper-mirror-corrosion-tests
- Checked an outside fact-check against IPC's public documents (IPC-TM-650 2.3.32D, 2.6.15C, 2.3.28.1; previews of J-STD-004B Am. 1 and 004D) and a third-party copy of the 1995 J-STD-004. Linked as external references; none ingested.
- `flux-activity-copper-mirror-corrosion-tests` revised: test tolerances, minor vs. major corrosion defined, halide limits by activity level, SIR limit on the worst-result rule, J-STD-001D organic L1 exception, 004D named as current.
- `rol0-vs-rol1-flux-designator` and `FluxClassification`: matching fixes. The suggested customer line in section 4B no longer implies a "0" rules out bound halogens.
- `rol1-halides-vs-rohs`, `IPC` and `overview`: halide limit, test-method date and current revision (004D) brought into line.
- **Resolved:** "0" = 0.0% (1995) vs. < 0.05% of flux solids (004B Am. 1). Different revisions.
- **New open conflict:** whether IPC-TM-650 2.3.28.1 catches bound halogens in paste (Warton, cored wire, vs. the 80 °C paste soak and Indium).
- Reviewer points not adopted: "worst result decides is misleading" (the 1995 text states the rule), the corrosion tolerances (quoted chamber capability, not test conditions), and "J-STD-001D clause unverifiable" (EPTAC quotes it).
- Not verified: the full 004B, 004C and 004D test tables.

## [2026-12-12] query | External fact-check of defects-by-process-root-causes
- Checked an outside fact-check against the raw sources and three NASA/JPL documents (linked or named as external; none ingested).
- `defects-by-process-root-causes` revised: four types of cause, paste vs. other causes in every table, evidence limits on single-study figures, tack and slump at placement, rows for graping, voiding, dewetting and electrochemical migration, and in-service failures split out.
- **Errors found and corrected (neither raised by the reviewer):**
  - Lead-free "15-30% higher failure rate" is from **impact tests**, not thermal cycling. The source page's quote had dropped those words.
  - Paste delay "~10%" vs. ball reflow "~6%" wetting-force loss: the 10% included the 6%. Fixed in the Intel source page, `WettingBehavior`, `bga-corner-hip-vs-nwo`, `flux-oxide-removal-vs-prevention` and `overview`.
  - `0201-tombstoning-diagnosis` said Huang et al. blamed component and lead issues for tombstoning; the paper says that about opens.
- `PostReflowDefects` (informal estimates; ten-part tombstoning sample) and `PickAndPlace` (tack; feeder claim has no data) updated to match.
- Reviewer points not adopted: "unsupported" or "unverifiable" verdicts on figures the raw sources confirm (70% bridging, first two boards, 0.01 mm SPI offset, NSMD volume, 20 s pre-heat, NWO 0 in 50 vs. 10%); the replacement text; calculators, ROI model and property matrix.
- NASA check: Ghaffarian's IPC-9701A comments support "better or worse depending on package and cycle". The 2008 JPL/Celestica paper and the 2025 HALT guide don't rank lead-free against tin-lead.
- Still unsourced: dewetting, slump during placement, placement force, paste-to-paste voiding comparison.

## [2026-12-13] edit | Neutral wording and Head-in-Pillow figure
- `qfp-bridging-shift-drift` and `rol0-vs-rol1-flux-designator` reworded to a neutral voice. One line each in `flux-oxide-removal-vs-prevention` and `cold-paste-condensation-solder-balling` too.
- **Error corrected:** the best paste in the Intel pre-heat test did not "barely change" after 30 s. Table 4 gives 0.95 → 0.96 (5 s) → 0.61 (30 s), a loss of about a third. Fixed in the Intel source page, `WettingBehavior`, `bga-corner-hip-vs-nwo` and `defects-by-process-root-causes`.
- Page text stored in `graph/` refreshed for the edited pages. Links between pages are unchanged.

## [2026-12-15] edit | ROL1 and RoHS page in a neutral voice
- `rol1-halides-vs-rohs`: the two draft customer replies in sections 4 and 5 replaced with neutral guidance on which document settles each question. Index line updated to match.
- **Claim removed:** the second draft said a paste "already meets RoHS" without checking its alloy or declaration.
- Page text stored in `graph/` refreshed. Links between pages are unchanged.
