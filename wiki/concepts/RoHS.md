---
title: "RoHS / WEEE Regulation"
type: concept
tags: [regulation, rohs, weee, lead-free, environmental]
sources: [differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing, differences-between-water-soluble-and-no-clean-solder-paste, kester-sac305, solder-paste-wikipedia]
last_updated: 2026-11-21
---

# RoHS / WEEE Regulation

## Definition
RoHS (Restriction of Hazardous Substances Directive, EU, introduced 2006) restricts hazardous substances — chiefly lead (Pb) — in electrical and electronic equipment. WEEE (Waste Electrical and Electronic Equipment Directive) complements it by governing proper disposal/recycling of e-waste. Together they are the primary regulatory driver behind the electronics industry's shift from tin-lead to lead-free solder systems.

## Key Aspects
- **Lead limit**: RoHS Article 4.1 (Directive 2011/65/EU) sets a maximum Pb content — [[kester-sac305]]'s SAC305 alloy spec targets ≤0.07% Pb max (Ultra Low Lead variant ≤0.05%), and separately [[differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing]] cites a general 0.1% Pb-in-joint compliance threshold.
- **Driver of the lead-free transition**: RoHS is credited with accelerating adoption of SAC (Sn-Ag-Cu), Sn-Cu, and Sn-Bi alloy paste systems in place of Sn-Pb — see [[SolderPaste]]'s existing leaded-vs-lead-free note.
- **Flux halides are not a RoHS criterion** (corrected 2026-10-05): this page previously said halogen-free ROL0 flux "aligns with RoHS." RoHS restricts ten substances (Pb, Hg, Cd, Cr⁶⁺, PBB, PBDE and four phthalates) and does not restrict flux halides, so a ROL1 flux does not by itself make a paste non-RoHS. Halogen-free is a separate customer or eco-label requirement, and ROL0 ≠ halogen-free. The only overlap is that PBB and PBDE are brominated; RoHS restricts those specific compounds, not bromine in general, and halogen-free status doesn't guarantee the PBDE limit (calculation in [[rol1-halides-vs-rohs]] §5). See [[rol1-halides-vs-rohs]] and [[rol0-vs-rol1-flux-designator]]. *The ten-substance list is general regulatory knowledge, not yet from an ingested source.*
- **WEEE**: focuses on end-of-life disposal/recycling rather than in-product material restriction; manufacturers must coordinate with PCB/component suppliers to ensure both RoHS material compliance and WEEE disposal compliance to access regulated markets.
- **Health/environmental rationale**: lead is documented to cause developmental/neurological harm and is linked to soil/water contamination from improper disposal — cited as the underlying justification for RoHS, independent of the mechanical/cost tradeoffs the transition introduces.

## Connections
- [[SolderPaste]] — RoHS as the regulatory backdrop for the lead-free alloy systems already covered.
- [[differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing]] — most detailed treatment of RoHS/WEEE's role in driving lead-free adoption, alongside the cost/reliability tradeoffs it introduces.
- [[FluxChemistry]] — flux families; halide content is a reliability question, not a RoHS one.
- [[rol1-halides-vs-rohs]] — customer case: "ROL1 means non-RoHS?" and how to reply.
- [[kester-sac305]] — concrete RoHS-compliant alloy specification (Pb ≤0.07%).

## Sources
- [[differences-between-lead-free-and-leaded-solder-paste-in-smt-manufacturing]] — RoHS/WEEE as drivers of the lead-free transition, and the cost/mechanical tradeoffs that follow.
- [[differences-between-water-soluble-and-no-clean-solder-paste]] — RoHS halogen-free residue alignment as a driver of no-clean flux adoption.
- [[kester-sac305]] — RoHS Article 4.1 compliance figures for a specific SAC305 alloy.
- [[solder-paste-wikipedia]] — J-STD-004B ROL0 halogen-free classification as a RoHS-adjacent flux standard.
