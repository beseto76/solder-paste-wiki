---
title: "Kester SAC305 Technical Data Sheet"
type: source
tags: [sac305, wave-soldering, selective-soldering, alloy-tds, contamination-limits]
date: unknown
source_file: raw/kester-sac305.md
---

## Summary
Manufacturer technical data sheet (Kester / MacDermid Alpha) for SAC305 solder **bar** alloy used in wave and selective soldering — not stencil-printed paste. Covers alloy specification, physical/thermal properties, recommended wave-solder process parameters, solder-bath copper management, and a detailed table of contamination action levels for the wave-solder pot.

## Key Claims
- **Alloy spec**: Sn balance, Ag 3.0 ± 0.2%, Cu 0.5 ± 0.1%, Pb ≤ 0.07% max (Ultra Low Lead variant ≤ 0.05%), plus tight impurity caps (As, Ni, Bi, Cd, Al, Zn, In, Fe, Sb). Complies with RoHS (EU 2011/65/EU) and J-STD-006C.
- **Physical properties**: melting point 217–219 °C; density 7.37 g/cm³; TCE 21.9 µm/m/°C (20–100 °C); specific heat 0.232 J/g·K; hardness 14.1 HV.
- **Process settings**: single-wave — pot temp 255–265 °C, conveyor 1.0–1.5 m/min, contact time 2.3–2.8 s; dual-wave — same pot temp/conveyor, contact time 3.0–3.5 s. Dross removal once per 8-hour run; copper check every 8,000 boards up to 40,000. Selective soldering pot temp is higher: 280–320 °C.
- **Copper management**: copper leaches into the bath from board/component contact (worst with OSP copper PCB finish) at ~0.01% Cu per 1,000 boards (average, from actual production data); recommended control band 0.5–0.95% Cu (max), since Cu > 1.0% raises the liquidus temperature and may require raising bath temperature. Controlled via replenishment-alloy additions.
- **Contamination action levels** (illustrative subset): Cd — noticeable joint-formation effect at 0.002%, high bridging/icicling at 0.005%; Zn — dulling/bridging/icicling and lack-of-adhesion at 0.005%; Al — as little as 0.005% raises dross rate; Au — solder turns sluggish/dull above ~0.1%; Fe — 0.02% causes gritty joints; As — dewetting above 0.03%; effects of Al, Cd, and Zn are cumulative (combined maxima drop to 0.0005%/0.002%/0.001% respectively when more than one is present).
- **Storage/warranty**: store 10–40 °C in a dry, non-corrosive environment; surface may dull (cosmetic only). Warranty: 2 years for >70% Pb alloys, 3 years for other alloys (incl. SAC305), from manufacture date.

## Key Quotes
> "Management of the copper level in the wave solder bath is critical to ensure low defects in the soldering process... This effect is at its most severe when using an OSP Copper finish on the PCB."

## Connections
- [[SolderPaste]] — SAC305 is the same alloy family (96.5/3/0.5 Sn-Ag-Cu) used in stencil-printed paste elsewhere in this wiki, but this source concerns solder **bar** for wave/selective soldering, a different deposition process from [[StencilPrinting]].
- [[differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing]] — this TDS's 217–219 °C melting point matches that source's cited 217–221 °C lead-free range.
- [[IntermetallicCompounds]] — copper pickup and bath contamination indirectly affect IMC-forming alloy chemistry at the joint.

## Contradictions
- **Scope note, not a contradiction**: despite covering "SAC305," this source is about wave/selective-soldering solder bar, not solder paste — a parallel to the existing wiki's flagged mismatch where [[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]]'s filename over-promised IPC-610 content. Here the mismatch is process (wave vs. reflow/paste), not defect-classification scope. Retained in the wiki because SAC305 alloy properties (melting point, composition) are directly relevant/comparable to the paste-form SAC305 discussed elsewhere.
