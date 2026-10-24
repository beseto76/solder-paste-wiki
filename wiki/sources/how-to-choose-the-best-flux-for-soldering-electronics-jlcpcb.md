---
title: "What Is the Best Flux for Soldering Electronics? Quick Selection Guide (JLCPCB)"
type: source
tags: [flux, no-clean, water-soluble, rosin, tacky-flux, vendor-blog]
date: 2025-12-30
source_file: raw/how-to-choose-the-best-flux-for-soldering-electronics-jlcpcb.md
---

## Summary
A PCB-manufacturer blog (JLCPCB; published 30 Dec 2025, updated 5 Feb 2026) recommending flux types by use case, with numeric specifications for four flux types. Mostly generic with several uncited numbers, and the raw file ends abruptly partway through the tacky-flux section (about 150 lines of a longer article), so later sections (selection criteria, application, defects) are missing. The first half of the file is site navigation.

## Key Claims
- **Uncited statistic**: "more than one-third (~35%)" of soldering defects are traced to improper flux selection or application.
- **Use-case picks**: SMT mass production → no-clean (REL0/ORL0); IPC Class 3 high-reliability (medical, aerospace, military) → water-soluble plus mandatory cleaning; manual soldering/rework → rosin (ROL) or tacky flux.
- **Rosin (RO, ROL)**: 15–25% rosin solids in IPA/ethanol; amber, sticky, non-corrosive residue; for prototypes, through-hole and rework; removable with >90% IPA; not for high-volume automation and can hurt conformal-coating adhesion.
- **No-clean (REL0, ORL0)**: 2–5% solids; post-reflow SIR >1×10¹¹ Ω; ionic contamination <0.5 µg/cm² NaCl equivalent; clear to light-amber residue; activators are weak organic acids (pKa >4.5) that decompose above ~250 °C plus chelating agents.
- **Water-soluble (OR)**: strong organic acids (adipic, glutaric, citric); high-to-very-high activity; must be cleaned within 2–4 h using DI water at 50–70 °C (>5 MΩ·cm), 3–5 min with agitation, final rinse >10 MΩ·cm; suited to BGA rework, aged parts, OSP finishes.
- **Tacky flux (SMT rework)**: viscosity 50,000–150,000 cps; tack time 4–8 h at 25 °C/50% RH; holding force 5–15 gf per component.

## Key Quotes
> "The best flux for soldering electronics is the one that meets your process capability and long-term reliability requirements, not the most aggressive formulation." — key takeaway

## Connections
- [[FluxChemistry]] — no-clean/water-soluble/rosin figures.
- [[FluxClassification]] — code usage (REL0/ORL0/ROL).
- [[differences-between-water-soluble-and-no-clean-solder-paste]] — paste-level counterpart.

## Contradictions
- Names **REL0/ORL0** as the standard no-clean codes, whereas [[back-to-the-basics-flux-mte-solutions-inc]] and [[how-to-select-solder-paste-flux-pcbcart]] name **ROL0** as the typical/gold-standard no-clean. Both appear in the market: [[what-a-j-std-004-classification-of-or-means-and-what-it-doesn-t-mean]] explains why OR no-clean pastes exist.
- Rosin solids 15–25% here vs. 15–45% in [[choosing-the-correct-flux-types-and-their-advantages-disadvantages]] (which splits reduced-solids and full-solids rosin).
- Uncited claims (35% of defects; SIR/ionic numbers) should be treated as indicative.
