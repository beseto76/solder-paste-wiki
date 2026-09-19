---
title: "Solder Joint Reliability Testing"
type: concept
tags: [reliability, thermal-cycling, humidity-aging, jedec]
sources: [crystals-11-00733-pdf]
last_updated: 2026-08-14
---

# Solder Joint Reliability Testing

## Definition
Standardized accelerated-aging protocols used to evaluate how solder joints degrade mechanically over time under thermal and environmental stress, as a proxy for field-service reliability.

## Key Aspects
- **Thermal cycling (TC)**: repeated temperature swings between a low and high extreme (e.g., JEDEC JESD22-A104, −40 °C to 125 °C) to induce mechanical fatigue from thermal-expansion mismatch. Cycle counts of 200–1000+ are typical benchmarks.
- **Temperature/humidity aging (TH)**: sustained exposure to elevated temperature and humidity (e.g., JEDEC JESD22-A101, 85 °C/85% RH) for extended durations (100s–1000+ hours), testing corrosion/diffusion-driven degradation.
- **Shear force testing**: mechanical pull/push test (e.g., JIS Z 3198-7) measuring the force needed to shear a component off its solder joint — the standard metric for comparing joint strength before/after aging.
- Higher aging temperature accelerates atomic diffusion (Arrhenius relation), which speeds IMC growth and grain coarsening — a key mechanism linking TC (with its 125 °C dwell) to more IMC growth than TH (85 °C) in [[crystals-11-00733-pdf]].

## Connections
- [[IntermetallicCompounds]] — TC/TH aging conditions drive IMC growth kinetics at the joint interface, which in turn affects fracture behavior and shear strength.
- [[SolderPaste]] — reliability testing evaluates the joints formed from various solder paste formulations.
- [[JEDEC]] — the standards body issuing the JESD22-A104 (TC) and JESD22-A101 (TH) protocols used here.

## Sources
- [[crystals-11-00733-pdf]] — TC (1000 cycles, −40 to 125 °C) and TH (1000 h, 85 °C/85% RH) reliability comparison of Sn–Bi vs. epoxy-reinforced Sn–Bi solder joints.
