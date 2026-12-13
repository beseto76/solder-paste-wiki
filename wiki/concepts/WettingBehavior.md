---
title: "Solder Wetting Behavior"
type: concept
tags: [wetting, wetting-balance, flux-activity, oxidation]
sources: [rehology-wetting-characterizations-flux-smta-pdf]
last_updated: 2026-12-13
---

# Solder Wetting Behavior

## Definition
How well molten solder spreads on and bonds to a metal surface, driven by flux activity removing surface oxides. Measured via a solder wetting balance: a coupon or ball is brought into contact with solder (or solder paste) and the force vs. time curve is recorded, yielding two key metrics — wetting force (mN) and wetting time (s). Good wetting = high force *and* short time.

## Key Aspects
- The classic isothermal wetting balance (coupon dipped in a molten solder pot) cannot test solder paste directly, since paste is a solder+flux mixture rather than pure solder; paste/solder-ball wetting requires a balance capable of running an actual reflow temperature profile.
- **Paste aging reduces wettability more than solder-ball aging does** (the Intel authors' conclusion). The size of the effect depends on the paste: after 5 s of pre-heat, one paste lost about an order of magnitude of wetting force (0.92 → 0.07, normalized), while the best paste was unchanged (0.95 → 0.96). By 30 s even the best paste had lost about a third (0.61). *(Corrected 2026-12-13 from Table 4: this used to say the best paste "barely changed after 30 s".)* In a separate test, a 20 s pre-heat at 232 °C raised wetting time 50%, because flux volatiles evaporated, paste viscosity rose and oxide removal became less efficient.
  - *Corrected 2026-12-12:* this bullet used to compare a ~10% force loss from the delay with ~6% from reflowing the ball twice. The 10% already included the ball's 6%. The delay alone cut force about 5%, so the two effects on **force** are similar; the difference is in wetting **time** ([[rehology-wetting-characterizations-flux-smta-pdf]], Table 6).
- **Head-and-Pillow (HnP) defect**: package/socket warpage during reflow delays contact between edge/corner solder balls and the paste until center balls have already collapsed — by then the paste's oxide-removal capacity has degraded (simulated in testing via paste pre-heat time before the wetting measurement), producing poor, non-coalesced joints at the edges/corners. Wetting-balance ranking of candidate pastes under simulated pre-heat delay predicted their real production HnP defect rates.
- **Non-Wet Open (NWO) defect**: package-corner-localized; caused by warpage plus *preferential adhesion of paste to the solder ball over the land pad*, causing the paste to lift entirely off the pad during reflow (no IMC forms on the pad). Counterintuitively, deliberately increasing solder-ball surface oxide via pre-bake (175 °C/24h or 200 °C/1h) reduced this preferential adhesion and eliminated NWO defects in an SMT validation run (none in 50 units, vs. a 10% rate for unbaked balls; one ball supplier), despite only a slight wetting-force reduction from the added oxide. This is an experiment that explains the mechanism, not a recommended production fix.
- Wetting-balance testing of production pastes correlated directly with real SMT yield: the paste with the best combined wetting force/time profile after baking also had the fewest NWO defects on the line.

## Connections
- [[SolderPaste]] — wetting behavior is a key functional property of the paste/flux system.
- [[IntermetallicCompounds]] — successful wetting (oxide removal + solder/pad contact) is the precondition for IMC formation; NWO joints show no IMC on the pad as a diagnostic of wetting failure.
- [[bga-corner-hip-vs-nwo]] — customer case applying the HnP/NWO mechanisms to corner failure-analysis signatures.
- [[PostReflowDefects]] — HnP and NWO are BGA-specific defect types explained by wetting-behavior failure modes, alongside the passive-component defects (tombstoning, opens, shorts) covered elsewhere.
- [[SolderPasteRheology]] — a related but distinct material characterization axis (bulk flow vs. surface wetting).

## Sources
- [[rehology-wetting-characterizations-flux-smta-pdf]] — wetting-balance methodology and its application to diagnosing/predicting HnP and NWO defect rates.
