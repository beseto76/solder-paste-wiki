---
title: "Solder Paste Jetting and Dispensing (Jet Printing)"
type: concept
tags: [jetting, dispensing, jet-printing, non-contact, npi, high-mix]
sources: [precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding, the-perfect-solder-paste-mycronic, solder-paste-jetting-and-jet-printing-solution-essemtec-ag, solder-paste-jetting-essemtec-sinerji-grup, the-benefits-of-an-all-in-one-solution-pick-and-place-jet-printer-and-glue-jetter-in-one-machine-for, indium-corporations-new-type-6-jetting-solder-paste-hits-market, j8-no-clean-jetting-solder-paste, dispensing-jetprinting-solder-paste-mbo, jet-printing-dispensing-solder-paste-solutions-inventec-performance-chemicals, what-is-solder-paste-koki-company-limited, deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]
last_updated: 2026-09-19
---

# Solder Paste Jetting and Dispensing (Jet Printing)

## Definition
Non-contact, stencil-free deposition of solder paste as discrete dots, either by syringe/needle dispensing or by high-speed **jetting** where a valve ejects nanolitre-scale droplets. It is programmed from CAD/Gerber data rather than a physical stencil, so deposit volume can be changed per pad in software. It complements rather than replaces [[StencilPrinting]], which remains the high-volume choice on planar boards.

## Key Aspects
- **When it wins**: no stencil cost or lead time (NPI, repair, lot size 1); ≤01005 components; cavities, height steps and 3D substrates; volume tuning per pad; adding paste on populated boards. When stencil printing wins: very high volumes on planar substrates ([[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]], [[jet-printing-dispensing-solder-paste-solutions-inventec-performance-chemicals]]). Hybrid lines print with a stencil and jet cavities/top-ups ([[the-benefits-of-an-all-in-one-solution-pick-and-place-jet-printer-and-glue-jetter-in-one-machine-for]]).
- **Dispensing vs. jetting**: dispensing pushes paste through a needle (contact, slower); jetting ejects droplets by a rapidly moving tappet or shockwave actuator. Nozzle-tappet valves form the droplet when the tappet slams closed; that impact can deform powder from spheres to flakes and film over the orifice, causing clogging.
- **Machines**: Mycronic MY500/MY700 (dots to 350 µm on the MY500 in 2014, "as fine as 210 µm" on the MY700 in 2022); Essemtec Shockwave valve (dot >200 µm / >1.9 nl; heater to 60 °C; speed 665,000 dots/h BGA pattern, 350,000 average, maximum 1,460,000 on the manufacturer's page or 1,100,000 on a reseller's); Vermes piezo tappet valves. Essemtec's three settings map 1.8–4 nl / 200–280 µm to 0.4 mm pitch/01005, 5–15 nl / 280–350 µm to 0.5 mm pitch/0201, 40–80 nl / 400–800 µm to ≥0402 ([[Essemtec]], [[Mycronic]]).
- **Paste requirements**: Type 5–7 powder (Type 6 SAC305 standard at several vendors; Type 5 for low-temperature/leaded alloys); flux content higher than printing paste — Fraunhofer found jettable/dispensable pastes had 55–62 vol% flux vs. 52% for printable paste, and that adding flux (to 59–62 vol%) made a printable paste dispense without clogging ([[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]]). Shear rates in jetting exceed 10³ s⁻¹ versus 1–10 s⁻¹ in printing ([[SolderPasteRheology]]). Anti-oxidation chemistry that ensures full coalescence ("graping" avoidance) is a selling point of Indium's PicoShot NC-6M ([[indium-corporations-new-type-6-jetting-solder-paste-hits-market]]).
- **Paste availability**: initially only dedicated jettable pastes; by 2022 Senju, Koki, Tamura, AIM, Almit, Alpha, Henkel and Indium supplied Mycronic-compatible pastes, including low-temperature and water-soluble. Products: [[AIMSolder]] J8 (T6; SAC305 and Sn63/Pb37; ≥200 µm deposits), MBO ORION 414 JP, Inventec ECOREL JP22/JP32/JP42.
- **Process control**: track dot size/volume/weight, dot stabilization (Fraunhofer saw the first ~1,000 dots larger, then a stable ~510 µm ±10), nozzle cleaning, paste viscosity and storage conditions.
- **Inspection and closed-loop repair**: jetted deposits are flatter than stencil deposits at equal volume; expected volume must come from the jet program (per-pad reduction ratios), not stencil Gerber data; 3D SPI can send missing-paste locations back to the jet printer for automatic top-up ([[the-perfect-solder-paste-mycronic]], [[SolderPasteInspection]]).
- **All-in-one platforms**: placing, paste jetting and adhesive jetting on one machine with Gerber-import "virtual stencil" recipes ([[PickAndPlace]]).

## Conflicts and uncertainties
- **Essemtec maximum speed**: 1,460,000 dots/h ([[solder-paste-jetting-and-jet-printing-solution-essemtec-ag]]) vs. 1,100,000 dots/h ([[solder-paste-jetting-essemtec-sinerji-grup]], also the uncited [[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]]); supported paste types Type 5–7 vs. Type 4–7.
- **Jetting viscosity**: the deep-research report's paste-viscosity claim is unsupported; the 2,000,000 mPa·s figure is a valve capability.
- Almost all quantitative performance claims (clog-free, low voiding, throughput) are vendor statements; the only controlled study is the 2014 Fraunhofer paper on older equipment.

## Connections
- [[StencilPrinting]] — the incumbent process.
- [[SolderPowderParticleSize]] — Types 5–7 powders.
- [[SolderPasteRheology]] — shear-rate regimes and flux fraction.
- [[SolderPasteInspection]] — pad-referenced 3D SPI and repair loop.
- [[PickAndPlace]] — combined platforms.
- [[Essemtec]], [[Mycronic]], [[AIMSolder]], [[IndiumCorporation]] — suppliers.

## Sources
- [[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]] — the one primary-research source.
- [[the-perfect-solder-paste-mycronic]] — MY700 + SPI closed loop.
- [[solder-paste-jetting-and-jet-printing-solution-essemtec-ag]], [[solder-paste-jetting-essemtec-sinerji-grup]], [[the-benefits-of-an-all-in-one-solution-pick-and-place-jet-printer-and-glue-jetter-in-one-machine-for]] — Essemtec platform.
- [[indium-corporations-new-type-6-jetting-solder-paste-hits-market]], [[j8-no-clean-jetting-solder-paste]], [[dispensing-jetprinting-solder-paste-mbo]], [[jet-printing-dispensing-solder-paste-solutions-inventec-performance-chemicals]] — paste products.
- [[what-is-solder-paste-koki-company-limited]] — dispensing as one of three application methods.
