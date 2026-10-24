# Wiki Lint Report — 2026-08-14

Full lint pass after all 7 queued `raw/` sources were ingested and the knowledge graph was rebuilt.

## Orphan Pages
1 found (informational, not a defect):
- `overview.md` has no inbound `[[wikilinks]]` — it's reached only via the plain markdown link in `index.md`. Expected for a top-level synthesis page per CLAUDE.md's index format.

## Broken Links
0 — all 104 extracted `[[wikilinks]]` resolve (verified programmatically during the knowledge-graph build).

## Missing Entity Pages
- **IPC standards** (IPC-7525, IPC J-STD-005) are referenced in `concepts/StencilPrinting.md` and `concepts/SolderPowderParticleSize.md`, and named across 3 different source documents, but have no consolidated reference page. Candidate: `concepts/IPCStandards.md` if more IPC-referencing sources are ingested later.
- No people/company entities (AIM, Intel, Wistron, City University of Hong Kong, NUAA) recur across 3+ pages, so no entity pages are warranted yet.

## Contradictions
None new beyond what's already documented inline in each source page's Contradictions section:
- Leaded (Sn-Pb) paste in `ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots.md` vs. lead-free systems (SAC, Sn-Bi, SnBiInZnAg) elsewhere — legacy/RoHS-exempt context, not an error.
- Two independent, non-conflicting explanations for the SMD/NSMD solder-volume gap — an SPI measurement artifact (`43-thesolderpasteprintingprocess...`) vs. real gasketing physics (`e39-s05-03-timothy-o-neil-pdf`), both recorded in `SolderPasteInspection.md`.
- Two different senses of "aging" across sources — pre-reflow paste/flux wettability degradation (`rehology-wetting-characterizations-flux-smta-pdf`) vs. post-joint reliability aging under thermal cycling/humidity (`crystals-11-00733-pdf`).

## Stale Summaries
None — every concept page's `last_updated` is 2026-08-14, current with all 7 ingested sources.

## Data Gaps
Questions the wiki cannot currently answer; candidate sources to close each gap:
- No formal IPC-610 acceptability/defect-classification criteria (a source filename referenced this but the actual content was general operator training, not classification data) — need an actual IPC-610 standard excerpt or summary.
- No stencil fabrication method comparison (laser-cut vs. chemically-etched vs. electroformed tradeoffs) — need a stencil-manufacturing-focused source.
- No automated optical inspection (AOI) methodology detail — only mentioned in passing in the pick-and-place source.
- No reflow oven thermal-profile design (ramp rates, zone counts, soak times) beyond scattered temperature/time values embedded in other sources.
- No lead-free alloy specification standard (e.g., J-STD-006) despite heavy SAC305/Sn-Bi coverage.
- No rework/repair process documentation.
