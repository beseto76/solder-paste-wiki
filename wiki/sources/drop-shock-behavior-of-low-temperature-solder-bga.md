---
title: "Drop/Shock Behavior of Low Temperature Solder BGA (Auburn / Universal Instruments)"
type: source
tags: [sn-bi, low-temperature, drop-shock, aging, bga, summary-only]
date: 2026-10-24
source_file: raw/drop-shock-behavior-of-low-temperature-solder-bga.md
---

## Summary
Tahat, Hamasha (Auburn University) and Meilunas (Universal Instruments), SMTA Proceedings, compare room-temperature aging effects on BGA drop/shock life for SAC305 and a bismuth-bearing low-temperature alloy called **L29**. **Only the publisher's summary and conclusions page was captured** (the full-PDF link redirected), so no G levels, sample sizes or Weibull numbers are available. The publication date isn't given on the page; the date above is the retrieval date. The key finding is that the LTS joints were weakest right after reflow and needed about a week at room temperature to stabilize, while SAC305 didn't change.

## Key Claims
- L29 joints were "inherently more brittle" than SAC305 because of their bismuth content, so L29 had to be tested at a **lower shock pulse** than SAC305. The two alloys' results are therefore not directly comparable.
- SAC305 drop life did not change with up to 50 days of room-temperature aging.
- L29 drop life **improved with aging**: samples tested right after reflow had **33–80% lower lifetime** than aged samples. The authors conclude L29 joints "require perhaps 7 days or longer to mechanically stabilize."
- Failures were mostly near the PCB pad side. IMC-to-nickel-layer failures at corner joints were linked to earlier failures and were most common for L29 tested right after reflow.
- Only L29 showed bulk-solder failure near the PCB pad, and it became more frequent with aging, suggesting the L29 intermetallic interface strengthens over time.

## Key Quotes
> "These results indicate that the L29 samples are quite weak coming out of reflow and require perhaps 7 days or longer to mechanically stabilize." — conclusions

## Connections
- [[LowTemperatureSolder]] — brittleness of Bi-bearing joints in drop, and a time-after-reflow effect.
- [[ReliabilityTesting]] — implication for test planning: when LTS drop tests are run after assembly changes the result.
- [[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]] — another drop study where Bi-bearing joints failed at interfaces.

## Contradictions
- None. Consistent with the wiki's existing picture of Bi-bearing joints as more brittle than SAC305.
- Caveat: L29's composition is not given here, so it can't be mapped onto the alloys in [[LowTemperatureSolder]].
