---
title: "Understanding Solder Paste Powder Sizes (AIM Solder)"
type: source
tags: [powder-size, type-4, type-5, aim-solder, vendor-blog]
date: 2026-09-19
source_file: raw/understanding-solder-paste-powder-sizes.md
---

## Summary
An AIM Solder introductory blog post on what "Type 4/T5/T6" mean, why powder size matters, and how to choose. Undated (© 2026; neighbouring posts include "2025: The Year of Type 5 Solder Paste"; `date` above is the ingest date). The selection-factor list and the size table image were stripped from the raw scrape.

## Key Claims
- Solder paste is powdered metal spheres in flux; "Type N" names the sphere size range.
- **Scale runs from Type 1 (largest) to Type 10 (smallest)**: Type 1 is 75–150 µm (about a hair's diameter); Type 10 is 1–3 µm (about a bacterium). Types beyond 10 "don't really exist yet".
- **Ranges given**: Type 3 25–45 µm; Type 4 20–38; Type 5 15–25; Type 6 5–15.
- **Evolution**: Type 3 was the norm (suits 0805 and 0603); Type 4 is now standard on most SMT lines (0201, 0.5 mm BGA); the shift is toward Type 5 and 6 for microLEDs, chip-scale packages and SiP.
- **Trade-off**: finer powder flows through finer apertures but is more prone to oxidation and needs stricter process control and costs more.
- **Rule of thumb**: use the largest powder size the application allows; AIM refers readers to its white paper "Solder Paste Powder: When to Downsize" (not ingested).

## Key Quotes
> "Stick with the largest powder size your application allows." — "How to Choose the Right Powder Size"

## Connections
- [[SolderPowderParticleSize]] — extends the Types list to 9–10.
- [[AIMSolder]] — company.
- [[the-ipc-j-std-004-defines-solder-flux-classification-by-applying-several-different-test-results-to-a]] — related AIM post repeating the "largest paste size that works" advice.

## Contradictions
- **Extends/conflicts with the Types 1–8 tables** in [[solder-paste-wikipedia]] and [[solder-paste-sierra-circuits]]: AIM says the scale goes to Type 10 (1–3 µm), whereas those sources stop at Type 8 (8–2 µm). Whether Types 9–10 are formally in IPC J-STD-005 is not established by these sources.
- Says Type 4 "dominates most SMT assembly lines", while [[solder-paste-type-3-vs-type-4-vs-type-5-pcbcart]] still frames Type 3 as the standard for ≥0.65 mm pitch; consistent if "most lines" reflects a shift to finer parts.
