---
title: "BGA Corner Failures: Head-in-Pillow vs. Non-Wet Open"
type: synthesis
tags: [bga, head-in-pillow, non-wet-open, warpage, wetting, failure-analysis, customer-case]
sources: [rehology-wetting-characterizations-flux-smta-pdf, the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]
last_updated: 2026-12-13
---

# BGA Corner Failures: Head-in-Pillow vs. Non-Wet Open

**Question answered:** A server-board customer sends X-ray and cross-section results on a large BGA. The failures are concentrated at the package corners, with two signatures. In A, the ball and paste both melted but never fused, leaving a visible boundary. In B, the pad is bare, the solder went up with the ball, and there's no intermetallic on the pad. What is each, and what do they tell you?

## 1. Naming the signatures

| Signature | Defect | Telltale sign |
|---|---|---|
| **A**: both melted, never fused, visible boundary | **Head-in-pillow** (HiP, also HnP/HoP) | A rounded "head" resting on a "pillow" of paste |
| **B**: bare pad, solder up with the ball | **Non-wet open** (NWO) | **No intermetallic on the pad**, so the pad never wetted ([[IntermetallicCompounds]]) |

Both concentrate at the corners because their common driver is **package warpage during reflow** ([[rehology-wetting-characterizations-flux-smta-pdf]]). iNEMI lists HoP and NWO among the warpage defects ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]).

## 2. Mechanisms

**Head-in-pillow**
- Warpage delays contact between the corner balls and the paste until after the center balls have collapsed.
- In the meantime the paste keeps heating in place and its flux is used up, so it can no longer remove enough oxide. When contact comes, the joint doesn't coalesce.
- **The paste matters.** Intel simulated the delay by pre-heating the paste before a wetting test. One paste lost about an order of magnitude of wetting force after only 5 s, while the best paste was unchanged at 5 s and had lost about a third by 30 s. That ranking matched the pastes' production HiP rates.
- **Paste aging outweighs ball aging**, by Intel's conclusion. A 20 s paste delay raised wetting time 50%, while reflowing the ball twice showed no clear trend in wetting time. On wetting force the two were similar, about 5–6% each *(corrected 2026-12-12: this bullet compared the delay's time effect with the ball's force effect)*. So look first for a paste that keeps its activity through the delay ([[WettingBehavior]], [[flux-oxide-removal-vs-prevention]]).

**Non-wet open**
- The paste sticks to the ball better than to the pad. As the corner lifts, it pulls the paste off the pad entirely, so the pad never wets and no intermetallic forms.
- **A finding that seems backward:** pre-baking the balls (175 °C/24 h or 200 °C/1 h in air) to build up a little more oxide reduced how strongly the paste stuck to them. NWO went from a 10% rate to none in 50 units, using one supplier's balls. This explains the mechanism; it isn't a fix to recommend to a customer.
- The paste with the best wetting after baking also had the fewest NWOs in production.

## 3. What it tells you, and what to ask for

- **Common cause:** corner warpage. The paste decides how well the joint survives it. For HiP, that means activity that lasts through the delay. For NWO, that means how the paste's grip on the ball compares with its grip on the pad.
- **Don't defend the paste or blame the customer yet.** Ask for:
  - warpage data across the reflow profile *(measurement method is general knowledge)*
  - the reflow profile itself, especially time before peak
  - SPI paste volume at the corner sites
  - ball alloy and pad finish
  - whether the package lot or the paste lot changed
- **Related levers in the wiki:** corner paste volume and the paste:ball ratio in hybrid low-temperature joints ([[snbi-laptop-not-drop-in]]), and the resin-gelling HoP-like defect with a fix of a ramp above 3 °C/s ([[ReflowSoldering]], [[PostReflowDefects]]).

## Open points
- The customer's actual question on this case hasn't been posed yet. This page records the diagnosis only.
- No ingested source gives warpage-measurement methods or limits for large server BGAs.

## Related
- [[PostReflowDefects]], [[WettingBehavior]], [[IntermetallicCompounds]], [[defects-by-process-root-causes]]
