---
title: "Solder Wetting Behavior"
type: concept
tags: [wetting, wetting-balance, flux-activity, oxidation]
sources: [rehology-wetting-characterizations-flux-smta-pdf]
last_updated: 2026-08-14
---

# Solder Wetting Behavior

## Definition
How well molten solder spreads on and bonds to a metal surface, driven by flux activity removing surface oxides. Measured via a solder wetting balance: a coupon or ball is brought into contact with solder (or solder paste) and the force vs. time curve is recorded, yielding two key metrics — wetting force (mN) and wetting time (s). Good wetting = high force *and* short time.

## Key Aspects
- The classic isothermal wetting balance (coupon dipped in a molten solder pot) cannot test solder paste directly, since paste is a solder+flux mixture rather than pure solder; paste/solder-ball wetting requires a balance capable of running an actual reflow temperature profile.
- **Paste aging reduces wettability** far more than solder-ball reflow/aging does: in one comparison, 2 reflow cycles of the solder ball itself dropped wetting force only ~6%, while a 20 s paste pre-heat delay dropped force ~10% and increased wetting time 50% (from flux volatiles evaporating and raising paste viscosity, reducing oxide-removal efficiency).
- **Head-and-Pillow (HnP) defect**: package/socket warpage during reflow delays contact between edge/corner solder balls and the paste until center balls have already collapsed — by then the paste's oxide-removal capacity has degraded (simulated in testing via paste pre-heat time before the wetting measurement), producing poor, non-coalesced joints at the edges/corners. Wetting-balance ranking of candidate pastes under simulated pre-heat delay predicted their real production HnP defect rates.
- **Non-Wet Open (NWO) defect**: package-corner-localized; caused by warpage plus *preferential adhesion of paste to the solder ball over the land pad*, causing the paste to lift entirely off the pad during reflow (no IMC forms on the pad). Counterintuitively, deliberately increasing solder-ball surface oxide via pre-bake (175 °C/24h or 200 °C/1h) reduced this preferential adhesion and eliminated NWO defects in production validation (0% vs. 10% baseline), despite only a slight wetting-force reduction from the added oxide.
- Wetting-balance testing of production pastes correlated directly with real SMT yield: the paste with the best combined wetting force/time profile after baking also had the fewest NWO defects on the line.

## Connections
- [[SolderPaste]] — wetting behavior is a key functional property of the paste/flux system.
- [[IntermetallicCompounds]] — successful wetting (oxide removal + solder/pad contact) is the precondition for IMC formation; NWO joints show no IMC on the pad as a diagnostic of wetting failure.
- [[bga-corner-hip-vs-nwo]] — customer case applying the HnP/NWO mechanisms to corner failure-analysis signatures.
- [[PostReflowDefects]] — HnP and NWO are BGA-specific defect types explained by wetting-behavior failure modes, alongside the passive-component defects (tombstoning, opens, shorts) covered elsewhere.
- [[SolderPasteRheology]] — a related but distinct material characterization axis (bulk flow vs. surface wetting).

## Sources
- [[rehology-wetting-characterizations-flux-smta-pdf]] — wetting-balance methodology and its application to diagnosing/predicting HnP and NWO defect rates.
