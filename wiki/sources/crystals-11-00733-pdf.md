---
title: "Study on the Reliability of Sn–Bi Composite Solder Pastes with Thermosetting Epoxy under Thermal Cycling and Humidity Treatment"
type: source
tags: [materials-science, sn-bi-solder, epoxy-resin, reliability-testing, intermetallic-compounds]
date: 2021-06-24
source_file: raw/crystals-11-00733-pdf.md
---

## Summary
Liu, Xue, Ni, Zhang, and Wu (Nanjing University of Aeronautics and Astronautics; *Crystals* 11(733), 2021) prepare a thermosetting-epoxy-reinforced Sn–58Bi composite solder paste (TSEP Sn–Bi) at 3, 5, and 7 wt% epoxy content, solder 0603 chip resistors to OSP-Cu pads, and compare mechanical reliability against plain Sn–Bi solder joints under JEDEC thermal cycling (−40 °C to 125 °C, up to 1000 cycles) and temperature/humidity aging (85 °C/85% RH, up to 1000 h). The cured epoxy forms a protective cover layer over the joint that provides ongoing mechanical reinforcement even after it embrittles with aging.

## Key Claims
- DSC: epoxy curing reaction peak temperature (Tp) = 151.4 °C; extrapolated onset (Te) = 142.96 °C — both above the Sn–Bi solder's melting point (139 °C), meaning the epoxy begins curing only *after* the solder has started melting, which reduces flux/resin residue trapped in the joint.
- A cured epoxy cover layer forms over the solder joint after reflow, thickening with higher epoxy content; at 7 wt% epoxy (TSEP Sn–Bi-7), pore defects appear from gas bubbles unable to escape during curing.
- The interfacial IMC is a thin Cu6Sn5 layer (no Cu3Sn observed); it grows slowly during 1000 h of 85 °C/85% RH aging, and grows faster under thermal cycling (125 °C high-temp dwell) due to the higher-temperature-driven Sn/Bi diffusion coefficient (Arrhenius relation) — consistent with Bi-phase segregation near the interface after cycling.
- **Shear force** (higher = better): TSEP Sn–Bi-x joints were 1.42–1.56× the plain Sn–Bi joint as-soldered; 1.23–1.35× higher after 1000 TC cycles; 1.14–1.27× higher after 1000 h TH — i.e., the epoxy-reinforcement advantage persists but shrinks under both aging regimes.
- TSEP Sn–Bi-5 (5 wt% epoxy) gave the most stable/reliable performance overall; TSEP Sn–Bi-7's shear force actually *decreased* under TH aging (52.68 N → 47.20 N after 1000 h), attributed to the pore defects formed at that higher epoxy loading.
- Fracture mode: plain Sn–Bi at 1000 TC cycles shows brittle fracture (cleavage along Bi-rich grains + intergranular fracture at Bi/Cu6Sn5 boundaries, driven by IMC/grain coarsening). TSEP Sn–Bi-5 fracture instead occurs mainly inside the solder, and the cured epoxy — though it becomes brittle and cracks after aging — still provides measurable mechanical reinforcement post-aging.

## Key Quotes
> "the shear force of the TSEP Sn–Bi-x (x = 3, 5, 7) solder joints were 1.42–1.56 times higher than the Sn–Bi solder joint" — Conclusions (as-soldered)

> "the cured epoxy resin still added a mechanical reinforcement to the solder joint, although it embrittled and cracked after TH 1000 h and TC 1000 cycles, which reduced the strengthening effect" — Conclusions

## Connections
- [[SolderPaste]] — a third distinct solder-paste family covered in this wiki: eutectic Sn–58Bi (RoHS-driven, low-temperature) reinforced with a thermosetting epoxy additive, distinct from the SAC-family conventional paste in [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]] and the SnBiInZnAg nanoparticle paste in [[1-s2-0-s2238785425015303-main-pdf]].
- [[IntermetallicCompounds]] — Cu6Sn5 growth at the Sn-Bi/Cu interface under thermal cycling vs. humidity aging; complements the low-temperature Cu6(Sn,In)5 growth study in [[1-s2-0-s2238785425015303-main-pdf]].
- [[ReliabilityTesting]] — JEDEC/JIS-standardized thermal cycling and temperature-humidity aging protocols used to evaluate solder joint mechanical reliability.

## Contradictions
- None identified against other ingested sources. Note: Sn–Bi solder is called out here as inherently brittle (Bi-phase), which aligns with [[1-s2-0-s2238785425015303-main-pdf]]'s introduction noting "Sn–Bi is too brittle" as motivation for alternative low-temperature alloy systems (SnBiIn, SnBiInZnAg) — consistent framing across both sources, not a contradiction.
