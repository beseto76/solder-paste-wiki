---
title: "JEDEC (standards body)"
type: entity
tags: [standards-body, jedec, thermal-cycling, moisture-sensitivity]
sources: [crystals-11-00733-pdf, solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]
last_updated: 2026-09-16
---

# JEDEC (standards body)

## Definition
JEDEC (Joint Electron Device Engineering Council) is the semiconductor/microelectronics standards body whose reliability and moisture-sensitivity standards are used across this wiki's solder-joint reliability testing and fine-pitch/BGA process content.

## Key Standards Referenced in This Wiki
- **JESD22-A104** — thermal cycling test method (e.g., −40 °C to 125 °C); used in [[crystals-11-00733-pdf]]'s 1000-cycle reliability comparison of Sn-Bi vs. epoxy-reinforced Sn-Bi solder joints — see [[ReliabilityTesting]].
- **JESD22-A101** — temperature/humidity aging test method (e.g., 85 °C/85% RH); the humidity-aging counterpart used in the same reliability study.
- **J-STD-020E** — moisture/reflow sensitivity classification for nonhermetic surface-mount devices; referenced in [[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]] as the standard governing thermal-profile guidelines to prevent thermal-shock damage on moisture-sensitive fine-pitch parts. Distinct from the thermal-cycling/humidity-aging protocols above — this one governs pre-reflow moisture exposure limits, not post-joint aging.

## Connections
- [[ReliabilityTesting]] — JEDEC thermal-cycling (JESD22-A104) and humidity-aging (JESD22-A101) protocols are the standard basis for the reliability testing documented there.
- [[IntermetallicCompounds]] — JEDEC aging protocols are the mechanism by which IMC growth kinetics are observed over time.
- [[IPC]] — a separate but frequently co-referenced standards body; J-STD-020E is jointly issued with IPC in some editions, but treated here under JEDEC per its JESD-prefix naming.

## Sources
- [[crystals-11-00733-pdf]] — JESD22-A104 thermal cycling and JESD22-A101 humidity aging protocols applied to Sn-Bi solder joint reliability.
- [[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]] — J-STD-020E moisture/reflow sensitivity classification cited for fine-pitch component handling.
