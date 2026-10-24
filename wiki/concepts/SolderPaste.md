---
title: "Solder Paste"
type: concept
tags: [solder-paste, smt, materials-science]
sources: [1-s2-0-s2238785425015303-main-pdf, 43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-, crystals-11-00733-pdf, e39-s05-03-timothy-o-neil-pdf, ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots, rehology-wetting-characterizations-flux-smta-pdf, differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing, differences-between-water-soluble-and-no-clean-solder-paste, kester-sac305, solder-paste-wikipedia, solder-paste-type-3-vs-type-4-vs-type-5-pcbcart, solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb, what-is-solder-paste-koki-company-limited, solder-paste-sierra-circuits, precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding, the-perfect-solder-paste-mycronic, improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in, low-melting-temperature-sn-bi-solder-effect-of-alloying-and-nanoparticle-addition-on-the-microstruct]
last_updated: 2026-09-19
---

# Solder Paste

## Definition
A suspension of metal solder powder (typically Sn-Ag-Cu alloy particles, or specialized low-melting-point alloys) in flux medium, used to form electrical/mechanical joints between components and substrates during reflow soldering. In SMT assembly it is stencil-printed onto PCB pads; in advanced packaging it can also take the form of solder nanoparticle suspensions.

## Key Aspects
- **Conventional SMT paste**: printed through a stencil, reflowed in an oven; performance governed by rheology, particle size, flux chemistry, and printing parameters (see [[StencilPrinting]]). Industry estimates put 50-70% of soldering defects at the printing stage ([[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]]).
- **Specialized low-temperature paste**: solder *nanoparticle* formulations (e.g., SnBiInZnAg) enable reflow as low as 100 °C for advanced packaging where thermal budget is constrained — see [[1-s2-0-s2238785425015303-main-pdf]] for oxidation-resistant nanoparticle doping and resulting [[IntermetallicCompounds]] growth.
- **Resin-reinforced low-temperature paste**: eutectic Sn–58Bi paste mixed with a thermosetting epoxy system (3-7 wt%) forms a cured protective cover layer over the joint, improving shear strength 1.4-1.6× as-soldered and maintaining a 1.1-1.4× advantage after aging, at the cost of pore defects at high epoxy loading — see [[crystals-11-00733-pdf]].
- **Leaded vs. lead-free**: traditional paste is tin-lead alloy + flux + alcohols (requires lead-exposure PPE/handling precautions); RoHS drove the shift to the lead-free systems (SAC, Sn-Bi, SnBiInZnAg) covered elsewhere in this wiki, though leaded paste remains legal/common in RoHS-exempt applications ([[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]]). Beyond regulation, lead-free (SAC305: 96.5% Sn / 3% Ag / 0.5% Cu) vs. leaded (Sn63Pb37) differ materially: lead-free melts higher (217-221 °C vs. ~183 °C), gives 25-35% greater joint tensile/shear strength but a 15-30% higher failure rate in standardized impact tests (thicker, more brittle IMC layers), and has higher surface tension (poorer wettability) than leaded — see [[differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing]] and [[RoHS]].
- **Flux chemistry**: alongside alloy and particle size, flux type (rosin / water-soluble / no-clean, per IPC J-STD-004) is a third core formulation axis governing cleaning requirements, residue corrosivity, and application suitability — no-clean dominates consumer electronics (~75% global market share) while water-soluble persists in high-reliability niches (medical, aerospace, automotive, flip-chip). See [[FluxChemistry]].
- **Non-stencil deposition (added 2026-09-19)**: paste can also be dispensed through a needle or **jetted** as nanolitre dots without a stencil; jetting pastes use Type 5–7 powder and more flux than printing pastes (55–62 vol% vs. ~52%) — see [[SolderPasteJetting]].
- **Low-temperature Sn-Bi paste**: see [[LowTemperatureSolder]] for the Sn-Bi alloying, nanoparticle and resin-reinforcement strategies for the brittle-bismuth problem.
- **Flux classification**: the J-STD-004 designator (e.g. ROL0) is composition + activity + halide, not a cleaning class — see [[FluxClassification]].
- **Handling & storage**: paste must be stirred to uniform consistency before use; has a defined shelf life and should never be mixed across paste/flux types; standard cold storage is 0-10 °C, refrigerated paste needs ~2-4 hours to reach room temperature before use (varies by container size); once spread on a stencil, paste quality degrades as alcohols evaporate (viscosity drift), accelerated by ambient temperature/humidity/airflow — idle printers may need paste kneaded before resuming. Opened containers should never be re-refrigerated. See [[StorageHandling]] for full detail ([[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]], [[solder-paste-storage-handling-best-practices-indium-corporation]], [[solder-paste-wikipedia]]).

## Connections
- [[IntermetallicCompounds]] — IMC formation at the solder/substrate interface is the mechanism by which solder paste creates a reliable joint.
- [[ReflowSoldering]] — the thermal process that transforms printed/deposited paste into a solid joint.
- [[StencilPrinting]] — the deposition process for conventional SMT paste.
- [[SolderPasteInspection]] — post-print, pre-reflow quality gate.
- [[PostReflowDefects]] — downstream failure modes tied to paste volume/placement.
- [[SolderPasteRheology]] — bulk flow/viscosity behavior governing printability.
- [[WettingBehavior]] — surface-wetting behavior governing joint formation and BGA-specific defects (HnP, NWO).
- [[RoHS]] — regulatory driver behind the lead-free alloy transition.
- [[FluxChemistry]] — flux-type classification and selection tradeoffs.
- [[StorageHandling]] — full storage/handling/shelf-life/pot-life guidance.
- [[SolderPowderParticleSize]] — particle-size classification as the third core formulation axis.
- [[SolderPasteJetting]] — jetting/dispensing deposition alternative to stencil printing.
- [[LowTemperatureSolder]] — Sn-Bi paste alloys.
- [[FluxClassification]] — J-STD-004 designator system.

## Sources
- [[1-s2-0-s2238785425015303-main-pdf]] — low-temperature SnBiInZnAg nanoparticle paste, antioxidation via Ag/Zn doping.
- [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]] — conventional SMT paste: stencil-printing parameters, SPI, and post-reflow defect correlation.
- [[crystals-11-00733-pdf]] — Sn-Bi paste reinforced with thermosetting epoxy resin; reliability under thermal cycling and humidity aging.
- [[e39-s05-03-timothy-o-neil-pdf]] — SAC305 paste across IPC particle-size types (T4/T5/T6); print transfer efficiency, consistency, and fresh-vs-aged storage effects.
- [[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]] — leaded solder paste composition, handling, storage, and shelf-life guidance (operator-training source).
- [[rehology-wetting-characterizations-flux-smta-pdf]] — rheology (shear/extensional viscosity) and wetting-balance characterization of flux/paste for BGA packages; links material properties to HnP and NWO defects.
- [[differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing]] — lead-free vs. leaded composition, melting point, mechanical properties, cost, and regulatory drivers.
- [[differences-between-water-soluble-and-no-clean-solder-paste]] — flux-chemistry comparison (no-clean vs. water-soluble).
- [[kester-sac305]] — SAC305 alloy spec (solder-bar form, wave/selective soldering).
- [[solder-paste-wikipedia]] — foundational reference: composition, deposition methods, full particle-size and flux-type classification tables, named rheological properties, storage, defects.
- [[solder-paste-type-3-vs-type-4-vs-type-5-pcbcart]] — particle-size/application selection guidance.
- [[solder-paste-working-with-fine-pitch-components-and-their-application-aivon-pcb]] — fine-pitch-specific paste/stencil/flux selection guidance.
- [[what-is-solder-paste-koki-company-limited]], [[solder-paste-sierra-circuits]] — introductory composition, types, application and stencil-design overviews (added 2026-09-19).
- [[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]], [[the-perfect-solder-paste-mycronic]] — jetting research and SPI integration.
- [[improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in]], [[low-melting-temperature-sn-bi-solder-effect-of-alloying-and-nanoparticle-addition-on-the-microstruct]] — Sn-Bi alloying studies.
