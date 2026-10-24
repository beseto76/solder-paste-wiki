---
title: "Low-Temperature Solder Paste: A Practical Sn-Bi Guide (JLCPCB)"
type: source
tags: [sn-bi, low-temperature, vendor-blog, lead-contamination, reflow-profile, step-soldering]
date: 2026-09-11
source_file: raw/low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb.md
---

## Summary
A JLCPCB vendor blog (Sep 2026) giving practical Sn-Bi paste guidance: alloys and melting points, when to use it and when not to, reflow profile, printing, and common problems. It is promotional (stencil coupon and service plugs) and mostly unreferenced. Its most useful content is a **linked NIST figure for the Sn-Bi-Pb ternary eutectic (95.3 ± 0.5 °C)** and clear "avoid drop-critical products" guidance.

## Key Claims
- **Temperatures**: Sn42Bi58 melts at 138 °C (eutectic) with a typical peak of 165–180 °C, about 70–80 °C below SAC305 (217–220 °C melt, ~230–250 °C peak).
- **Sn-Bi-Ag variants**: near-eutectic Sn42Bi57.6Ag0.4 melts at ~137–142 °C. Off-eutectic Sn64Bi35Ag1 melts over ~138–176 °C (a wide pasty range) and is "not a drop-in low-temp paste". About 0.5% Ag improves wetting and microstructure, but above ~1 wt% Ag the Ag₃Sn phase grows and ductility falls.
- **Lead contamination**: "Never mix Sn-Bi with leaded (Sn-Pb) solder." Bi, Sn and Pb form a ternary eutectic at **95.3 ± 0.5 °C** (NIST). Leaded HASL finishes and leaded component terminations are also lead sources. Keep pastes, stencils, squeegees and rework tools separate.
- **Brittleness**: ductile β-Sn plus a brittle Bi phase gives poorer drop, shock and mechanical-stress performance than SAC305. Ag helps but "does not turn Sn-Bi into a rugged alloy". Avoid handhelds, wearables, automotive and drop-critical products unless qualified. Sn-Bi is stronger in tensile terms but less ductile, so it absorbs less energy before cracking under drop, shock or bending.
- **Uses**: heat-sensitive parts, warpage on large or thin boards, and step soldering, since a 165–180 °C second pass doesn't remelt SAC305.
- **Process notes**: keep area ratio ≥0.66 as for SAC305. Sn-Bi can oxidize, so storage, warm-up and stencil life matter more. A peak that is too low or a time above liquidus that is too short gives incomplete reflow and dull, grainy joints. Large low-standoff parts can void.
- **Compliance**: bismuth isn't RoHS-restricted, so Sn-Bi pastes are RoHS- and REACH-compatible.

## Key Quotes
> "Bismuth, tin and lead together form a ternary eutectic measured by NIST at 95.3 +/- 0.5 C." — trade-offs section

> "A small silver addition helps, but it does not turn Sn-Bi into a rugged alloy." — trade-offs section

## Connections
- [[LowTemperatureSolder]] — Pb-contamination hazard and use/avoid guidance.
- [[dispensing-jetprinting-solder-paste-mbo]] — lists Sn18Pb32Bi50 at 98 °C, consistent with the NIST ~95 °C ternary eutectic.
- [[RoHS]] — Bi not restricted.
- [[ReflowSoldering]] — low-temperature profile numbers.
- [[StorageHandling]] — oxidation-prone Sn-Bi needs tighter handling.

## Contradictions
- Minor: melting point given as 138 °C here vs. 138–139 °C elsewhere in the wiki (rounding).
- Peak 165–180 °C here vs. 165–175 °C in [[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]]. These are overlapping ranges, not a conflict.
- Ag guidance ("above ~1 wt% ductility falls") sits next to commercial Sn42Bi57Ag1 in [[dispensing-jetprinting-solder-paste-mbo]]. 1% is at the stated limit, not beyond it.
