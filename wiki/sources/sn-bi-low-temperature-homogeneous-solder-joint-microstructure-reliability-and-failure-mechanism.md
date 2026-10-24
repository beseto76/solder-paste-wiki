---
title: "Sn-Bi Low-Temperature Homogeneous Solder Joint Microstructure, Reliability and Failure Mechanism (Intel)"
type: source
tags: [sn-bi, low-temperature, hybrid-joint, homogeneous-joint, drop-shock, thermal-cycling, bga, intel]
date: 2020-01-21
source_file: raw/sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism.md
---

## Summary
Badwe, Byrd, Jin and Goonetilleke ([[Intel]]; SMTA International paper reprinted in *Circuits Assembly*, Jan 2020) compare **hybrid** SAC-LTS BGA joints (SAC sphere soldered with Sn-Bi paste) against **homogeneous** LTS joints (Sn-Bi sphere with Sn-Bi paste) on a 0.43 mm-pitch BGA on a 700 µm motherboard-style PCB. Homogeneous LTS joints gave more predictable thermal-cycling life, no hot tearing, and drop-shock capability close to all-SAC joints, while hybrid joints were weaker in drop. The study frames motherboard LTS adoption around warpage reduction and uses enhanced ("doped") Sn-Bi alloys, not plain eutectic Sn42Bi58. The drop-capability table (Table 4) and the thermal-cycle table (Table 3) are images and their numbers were not captured.

## Key Claims
- **Why LTS on motherboards**: thin components and boards warp less at low peak reflow, which enables pitch and form-factor scaling. New Sn-Bi alloys "engineered for increased ductility" let SAC BGA-LTS joints meet board-level reliability requirements.
- **Two joint types**: a hybrid joint has an unmelted SAC region at the package side over a Bi-mixed region at the PCB side. A homogeneous joint has Bi throughout.
- **Paste:ball volume ratio** controls hybrid joints. A ratio of **0.5** "has been repeatedly demonstrated" to optimize reliability. Well below 0.5 gives poor joints and PCB-side cracks (T3). Well above 0.5 lets small amounts of Bi reach the package interface; **5–12 wt% Bi sharply reduces elongation**, which is believed to cause low-cycle brittle package-side (T2) failures.
- **Hot tearing**: in non-eutectic or partly melted joints, dynamic warpage strains joints that are not yet fully solid during cooling. Hybrid joints are worse because the unmelted SAC ball acts as a standoff and prevents full collapse. Fully melted homogeneous joints collapse fully and showed no hot tearing.
- **Drop shock**: earlier work showed hybrid SAC-LTS joints with eutectic Sn-Bi have **reduced drop capability** compared with all-SAC joints; ductility-doped Sn-Bi improves this. The authors attribute part of the hybrid weakness to poor control of Bi mixing and Bi at the package interface.
- **Drop test setup**: 0.43 mm BGA, 700 µm board, no corner adhesive, 2 ms half-sine pulse starting at 80 G and stepping up 5 G after every five drops, reported as <1% fail at 90% LCL.
- **Drop results**: all failures were at package corners. All-SAC joints failed mainly by **pad cratering** in the laminate. Hybrid joints cracked at the solder-to-PCB-pad interface, so the hybrid metallurgy was weaker than the ENEPIG-SAC interface. Homogeneous LTS cracked mostly (>70%) at the package interface. Ranking: all-SAC highest; homogeneous LTS "almost as well as" all-SAC for critical-to-function pins; hybrid with optimized Bi mixing next; hybrid with excess Bi mixing worst.
- **Thermal cycling** (−40/85 °C, 30 min): homogeneous LTS gave a much better Weibull slope (β, predictability) than hybrid. Characteristic life depended on the paste: lower than hybrid for paste A, higher for paste B. Hybrid failures were split between PCB and package interfaces, and that split correlated with low β.
- **Bi refinement matters**: the best leg had finer Bi phase after cycling. Fine Bi pins cracks at Bi/Sn interfaces; coarse Bi lets cracks run along Sn/Bi boundaries or through brittle Bi.
- **Field correlation is open**: Bi-diffusion-driven failure may differ from SAC's IMC-driven failure, so thermal-cycle life still needs correlating to real use.

## Key Quotes
> "A ratio of 0.5 has been repeatedly demonstrated to optimize the solder joint reliability performance." — paste:ball volume ratio discussion

> "Previous investigations have shown hybrid SAC-LTS solder joints formed with eutectic SnBi solders can show reduced mechanical drop capability compared with homogenous SAC solder joints." — introduction

> "Both hybrid sample legs cracked preferentially at the solder joint-PCB pad interface, indicating the hybrid SAC-LTS metallurgy is weaker than the ENEPIG-SAC interface." — drop-shock results

## Connections
- [[LowTemperatureSolder]] — adds the hybrid/homogeneous distinction, drop data and the warpage motivation.
- [[HybridSolderJoints]] — new concept page built largely from this source.
- [[ReliabilityTesting]] — board-level drop test method (2 ms half-sine, G-step) and thermal cycling.
- [[PostReflowDefects]] — hot tearing as an LTS-specific defect.
- [[Intel]] — author organization.
- [[properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process]] — independent mixing data that also concludes volume, not time, controls mixing.
- [[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]] — iNEMI follow-on thermal-cycling data.

## Contradictions
- Qualifies the unverified claim in [[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]] that hybrid systems reach SAC305-level drop shock: here hybrid joints were the *weakest* construction in drop, and only homogeneous LTS approached all-SAC.
- Not a contradiction but a scope note: [[crystals-11-00733-pdf]] tested plain Sn-58Bi; this study used proprietary ductility-doped alloys, so its better results do not transfer to plain Sn42Bi58.
