---
title: "Solder Joint Reliability Testing"
type: concept
tags: [reliability, thermal-cycling, humidity-aging, jedec, drop-shock]
sources: [crystals-11-00733-pdf, sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism, drop-shock-behavior-of-low-temperature-solder-bga, the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi, does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium, effect-of-flux-activator-reflow-flux-residue-climatic-reliability-springer-2023]
last_updated: 2026-12-06
---

# Solder Joint Reliability Testing

## Definition
Standardized accelerated-aging protocols used to evaluate how solder joints degrade mechanically over time under thermal and environmental stress, as a proxy for field-service reliability.

## Key Aspects
- **Thermal cycling (TC)**: repeated temperature swings between a low and high extreme (e.g., JEDEC JESD22-A104, −40 °C to 125 °C) to induce mechanical fatigue from thermal-expansion mismatch. Cycle counts of 200–1000+ are typical benchmarks.
- **Temperature/humidity aging (TH)**: sustained exposure to elevated temperature and humidity (e.g., JEDEC JESD22-A101, 85 °C/85% RH) for extended durations (100s–1000+ hours), testing corrosion/diffusion-driven degradation.
- **Shear force testing**: mechanical pull/push test (e.g., JIS Z 3198-7) measuring the force needed to shear a component off its solder joint — the standard metric for comparing joint strength before/after aging.
- Higher aging temperature accelerates atomic diffusion (Arrhenius relation), which speeds IMC growth and grain coarsening — a key mechanism linking TC (with its 125 °C dwell) to more IMC growth than TH (85 °C) in [[crystals-11-00733-pdf]].
- **Board-level drop/shock (added 2026-10-24)**:
  - Intel's LTS study used a drop table with a 2 ms half-sine pulse, starting at 80 G and stepping up 5 G after every five drops, with in-situ daisy-chain monitoring. Capability was reported as <1% fail at 90% lower confidence limit ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]]).
  - Bi-bearing joints can be so brittle that they must be tested at a lower pulse than SAC305, which prevents direct comparison ([[drop-shock-behavior-of-low-temperature-solder-bga]]).
- **Time after reflow matters for LTS**: an LTS alloy's drop life was 33–80% lower right after reflow than after room-temperature aging, and needed about 7 days or more to stabilize. SAC305 was unaffected. An LTS drop test run too soon after assembly therefore understates capability ([[drop-shock-behavior-of-low-temperature-solder-bga]]).
- **Choosing a TC profile for Bi-Sn**: a 100 °C upper dwell sits near Bi-Sn melting onset. iNEMI ran IPC-9701B TC1 (0/100 °C) alongside −15/85 °C so that Bi-Sn and SAC see more comparable homologous temperatures at the same 100 °C ΔT ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]).
- **Flux-residue electrical tests (added 2026-12-06)**: these test the residue, not joint fatigue.
  - J-STD-004B SIR on IPC-B-24 comb boards, pass at ≥100 MΩ: ROL0 and ROL1 pastes with Type 3, 4.5 and 6 powder all passed with no measurable size effect ([[does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]]).
  - Climatic SIR at 60 °C / 98% RH plus impedance spectroscopy under dummy SMT parts: residue films opened and released activator; leakage depended on activator chemistry, residue spread and component stand-off height ([[effect-of-flux-activator-reflow-flux-residue-climatic-reliability-springer-2023]]).
- **Not yet covered**: board-level bend testing (e.g. cyclic or monotonic bend), with no source yet for Sn-Bi.

## Connections
- [[IntermetallicCompounds]] — TC/TH aging conditions drive IMC growth kinetics at the joint interface, which in turn affects fracture behavior and shear strength.
- [[SolderPaste]] — reliability testing evaluates the joints formed from various solder paste formulations.
- [[JEDEC]] — the standards body issuing the JESD22-A104 (TC) and JESD22-A101 (TH) protocols used here.
- [[HybridSolderJoints]] — drop and TC results for hybrid vs. homogeneous LTS BGA joints.
- [[iNEMI]] — LTSPR project thermal-cycling program.

## Sources
- [[crystals-11-00733-pdf]] — TC (1000 cycles, −40 to 125 °C) and TH (1000 h, 85 °C/85% RH) reliability comparison of Sn–Bi vs. epoxy-reinforced Sn–Bi solder joints.
- [[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]] — drop-table method and hybrid/homogeneous LTS results.
- [[drop-shock-behavior-of-low-temperature-solder-bga]] — post-reflow aging effect on LTS drop life.
- [[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]] — IPC-9701B TC1 vs. −15/85 °C profile choice.
- [[does-solder-particle-size-impact-electrical-reliability-no-clean-flux-residue-indium]] — J-STD-004B SIR of no-clean residue vs. powder size.
- [[effect-of-flux-activator-reflow-flux-residue-climatic-reliability-springer-2023]] — climatic SIR and impedance of flux residue vs. activator chemistry.
