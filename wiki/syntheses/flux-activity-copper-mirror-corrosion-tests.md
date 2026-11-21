---
title: "Flux Activity Classification: Copper Mirror and Corrosion Tests"
type: synthesis
tags: [flux, j-std-004, ipc-tm-650, copper-mirror, corrosion, sir, classification]
sources: [back-to-the-basics-flux-mte-solutions-inc, deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo, flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac, j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder]
last_updated: 2026-11-21
---

# Flux Activity Classification: Copper Mirror and Corrosion Tests

**Question answered:** What are the copper mirror and corrosion tests that J-STD-004 uses to assign a flux's activity level (L / M / H)?

Both tests come from the IPC test methods manual, **IPC-TM-650**. J-STD-004 uses their results to set the activity letter in the four-character designator, for example the **L** in ROL0 ([[FluxClassification]]).

**The letter is earned by test results, not by recipe.** It doesn't record how much activator the formulator added. It records how the flux and its residue *behave* on copper and between conductors. Two fluxes with the same amount of activator can land at different levels, depending on which activator is used, how it breaks down in reflow, and what residue is left.

**Terminology:** say **activity level**, not "activator level." Using the wrong term in front of a customer's chemist costs credibility.

> **Sourcing note:** the wiki's sources give only the copper mirror pass/fail bands ([[back-to-the-basics-flux-mte-solutions-inc]]) and the method number 2.3.32 ([[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]]). The procedure details (film thickness, times, temperatures, humidity, magnification), the corrosion test, and the "worst result decides" rule are **general knowledge, not yet supported by an ingested source**. Check them against IPC-TM-650 and J-STD-004B before quoting them to a customer.

## 1. Copper mirror test (IPC-TM-650 2.3.32)

**What it measures:** how aggressively the raw, unheated flux attacks copper.

**Procedure**
1. A glass slide is coated with a very thin copper film (about 50 nm), thin enough that light shows through. This is the "mirror."
2. A drop of the flux under test goes on the mirror. A drop of a reference flux, plain rosin in isopropyl alcohol, goes next to it.
3. The slide sits for **24 hours** at room temperature and about 50% relative humidity.
4. The flux is rinsed off with isopropyl alcohol, and the slide is viewed against a white background.

**How to read it:** look for breakthrough, where the flux has eaten all the way through the copper film so the white background shows.

| Result | Activity |
|---|---|
| No breakthrough (discoloration is allowed) | **L** |
| Breakthrough over less than 50% of the area under the drop | **M** |
| Breakthrough over more than 50% of the area | **H** |

## 2. Corrosion test (IPC-TM-650 2.6.15)

**What it measures:** whether the residue left *after soldering* corrodes copper over time, in humid heat.

**Procedure**
1. A clean copper test piece, usually with a small cup pressed into it, is used as the base.
2. Solder is melted on it with the flux under test. For paste, the paste itself is reflowed on it. This leaves real post-solder residue on copper.
3. The piece is stored at **40 °C and 93% relative humidity for 10 days**.
4. It's inspected under about 20× magnification and compared with how it looked before.

**What counts as corrosion:** green or blue-green discoloration, white spots, or pitting where the residue meets the copper.

| Result | Activity |
|---|---|
| No evidence of corrosion | **L** |
| Minor corrosion | **M** |
| Major corrosion | **H** |

## 3. How the tests combine

The activity level isn't set by any one test. The flux has to meet the requirements for that level on **all** of them, so the worst result decides:

| Test | What it looks at |
|---|---|
| Copper mirror | The raw flux on its own |
| Corrosion | The residue after soldering |
| Surface insulation resistance (SIR) | Whether the residue lets current leak between closely spaced conductors under heat, humidity and voltage. An L flux has to pass without the board being cleaned. |
| Halide content | Sets the **0 / 1** digit, not the letter. The current method heats the sample before measuring, per IPC-TM-650 2.3.28.1 ([[j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder]]). |

[[back-to-the-basics-flux-mte-solutions-inc]] simplifies this by implying copper mirror alone decides the activity level. The real standard combines several tests ([[FluxClassification]]).

## 4. Practical use: a ROL0 spec vs. a ROL1 paste

When a reliability customer (for example, medical) whose spec says ROL0 is offered a ROL1 paste, the corrosion and SIR results matter most. They test exactly the risk the spec worries about, which is residue left on the board doing damage in humid service. A deviation request should come with:
- SIR and corrosion test results
- The measured halide content
- Which J-STD-004 revision the paste was tested to. The halide test changed in 2008 and 2011, so an older ROL0 can test as ROL1 today without any change to its chemistry ([[j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder]]).

J-STD-001D allows L0 and L1 fluxes of rosin, resin or organic composition ([[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]]), but a stricter customer spec overrides it. Using ROL1 against a ROL0 spec is a deviation that only the customer can approve.

## Open conflict

- **What "0" means for halide content:** less than 0.05% by weight ([[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]]; this also matches the author's understanding of J-STD-004B) vs. 0.0% ([[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]]). Unresolved until the standard is ingested.

## Related

- [[FluxClassification]], [[FluxChemistry]], [[IPC]]
- [[flux-oxide-removal-vs-prevention]]: what the flux activators actually do chemically.
