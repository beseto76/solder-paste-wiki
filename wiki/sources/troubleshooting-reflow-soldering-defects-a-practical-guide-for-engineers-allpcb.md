---
title: "Troubleshooting Reflow Soldering Defects: A Practical Guide for Engineers"
type: source
tags: [reflow-soldering, tombstoning, bridging, solder-balling, incomplete-scrape]
date: 2025-05-28
source_file: raw/troubleshooting-reflow-soldering-defects-a-practical-guide-for-engineers-allpcb.md
---

## Summary
A PCB-fab vendor blog post (ALLPCB, author "Adrian") framed as a troubleshooting guide for three reflow-soldering defects — solder bridging, tombstoning, and solder balling. **The raw scrape of this source is largely skeletal**: section headers ("What Causes X", "Solutions to Prevent X") are present, but the actual bulleted cause/solution lists under each heading were not captured by the page-to-markdown conversion — likely because the original page rendered them as JS-driven or otherwise non-text-extracted list elements. What remains is topic framing and a short, generic conclusion, not substantive new technical content.

## Key Claims
- Identifies solder bridging, tombstoning, and solder balling as the three focal reflow-soldering defects, defining each at a high level:
  - **Solder bridging**: excess solder creates an unintended connection between adjacent pads/pins, often causing a short circuit.
  - **Tombstoning**: a component lifts on one end during reflow, standing vertically; primarily affects small passive components (resistors, capacitors).
  - **Solder balling**: small spherical solder beads form on the PCB surface or near joints, which can cause shorts if they migrate.
- States a general troubleshooting philosophy: attribute defects to "an improper reflow profile, stencil design issues, or material quality," recommend a systematic step-by-step diagnostic approach, and emphasize prevention (regular process-parameter monitoring, quality-control systems) over rework.
- No specific numeric data, causes, or remediation steps survive in the captured content — the "General Reflow Soldering Troubleshooting Guide" and "Best Practices" sections are present only as headers with no visible body text.

## Connections
- [[PostReflowDefects]] — the three named defects (bridging, tombstoning, solder balling) match the defect taxonomy already established there from the production-data study, though this source adds no new causal detail beyond what's already documented.
- [[ReflowSoldering]] — general framing of reflow as the thermal step that can introduce these defects.

## Contradictions
- None found — the source offers no new claims to be consistent or inconsistent with existing content, due to the content-extraction gap noted above.
- **Data-quality flag**: this source should not be treated as adding technical depth to [[PostReflowDefects]] or [[SolderPasteRheology]] beyond re-confirming the standard three-defect taxonomy. If a future ingest can retrieve the full original article (with its cause/solution bullet lists intact), it should supersede this page.
