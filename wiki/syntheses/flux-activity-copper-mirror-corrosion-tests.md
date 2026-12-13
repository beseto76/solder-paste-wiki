---
title: "Flux Activity Classification: Copper Mirror and Corrosion Tests"
type: synthesis
tags: [flux, j-std-004, ipc-tm-650, copper-mirror, corrosion, sir, halide, classification]
sources: [back-to-the-basics-flux-mte-solutions-inc, deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo, flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac, j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder]
last_updated: 2026-12-12
---

# Flux Activity Classification: Copper Mirror and Corrosion Tests

**Question answered:** What are the copper mirror and corrosion tests that J-STD-004 uses to assign a flux's activity level (L / M / H)?

Both tests come from the IPC test methods manual, **IPC-TM-650**. J-STD-004 uses their results to set the activity letter in the four-character designator, for example the **L** in ROL0 ([[FluxClassification]]).

**The letter is earned by test results, not by recipe.** It doesn't record how much activator the formulator added. It records how the flux and its residue *behave* on copper and between conductors. Two fluxes with the same amount of activator can land at different levels, depending on which activator is used, how it breaks down in reflow, and what residue is left.

**Terminology:** say **activity level**, not "activator level." Using the wrong term in front of a customer's chemist costs credibility.

> **Sourcing note (2026-12-12):** the two procedures below were checked against IPC's own published methods, 2.3.32D and 2.6.15C (both June 2004). The halide limits were checked against IPC's preview of J-STD-004B Amendment 1 (2011). The current revision is **J-STD-004D** (listed by ANSI as 2024). Its test table isn't public, so the L / M / H pass criteria and the "worst result decides" rule are confirmed only in a copy of the 1995 original [5]. AIM says 004D's testing requirements are "largely the same" as 004B's [6]. Check the revision your customer cites before quoting limits. Numbers in brackets are the external references at the end.

## 1. Copper mirror test (IPC-TM-650 2.3.32D)

**What it measures:** how aggressively the flux itself, before soldering, attacks copper.

**Procedure** [1]
1. A glass slide is coated with a very thin copper film (about 50 nm), thin enough that about 10% of light shows through. This is the "mirror."
2. A drop of the flux under test goes on the mirror. Solder paste is applied directly, about 0.5 mm thick and 8 mm across. A drop of a reference flux, plain rosin in isopropyl alcohol, goes next to it.
3. The slide sits for **24 ± ½ hours** at **23 ± 2 °C and 50 ± 5% relative humidity**.
4. The flux is rinsed off with isopropyl alcohol, and the copper film is examined.

**How to read it:** look for breakthrough, where the flux has eaten all the way through the copper film. Discoloration or partial thinning of the film is **not** a failure.

| Result | Activity |
|---|---|
| No breakthrough | **L** |
| Breakthrough over less than 50% of the test area | **M** |
| Breakthrough over more than 50% of the test area | **H** |

**Paste exception (1995 text):** if a paste misses L as received, its flux may be retested after reflow, and an L result then counts for this test [5]. *Not confirmed in later revisions.*

## 2. Corrosion test (IPC-TM-650 2.6.15C)

**What it measures:** whether the residue left *after soldering* corrodes copper over time, in humid heat.

**Procedure** [2]
1. A clean copper test piece with a small cup pressed into it is used as the base.
2. Solder is melted on it with the flux under test. For paste, 0.3 g of the paste itself is melted in the cup, or run through the supplier's recommended reflow profile. This leaves real post-solder residue on copper.
3. The piece is examined at 20× magnification, then stored at **40 ± 1 °C and 93 ± 2% relative humidity for 240 hours (10 days)**.
4. It's examined again at 20× and compared with how it looked before.

**What counts as corrosion:** a reaction between the copper, the solder and the flux residue that develops *during* the humidity exposure. Color change from the soldering heat itself is ignored.

| Result | What it looks like | Activity |
|---|---|---|
| No evidence of corrosion | No change beyond the initial soldering heat | **L** |
| Minor corrosion | White or colored spots in the residue, or a green-blue color change, **without** pitting | **M** |
| Major corrosion | Green-blue discoloration **with** pitting of the copper, or growths where residue meets copper | **H** |

So color alone points to minor corrosion. Pitting or growths make it major.

## 3. How the tests combine

The activity level isn't set by any one test. The flux has to meet the requirements for that level on **all** of them, so the worst result decides. The 1995 standard says this directly: a flux that meets some L requirements but not all of them is classified M or H [5].

| Test | What it looks at |
|---|---|
| Copper mirror | The flux before soldering |
| Corrosion | The residue after soldering |
| Surface insulation resistance (SIR) | Whether the residue lets current leak between closely spaced conductors under heat, humidity and voltage. An L flux has to pass without the board being cleaned. |
| Halide content | Sets the **0 / 1** digit, and also limits which letter the flux can have (see below). |

**The limit to "worst result decides":** in the 1995 table, SIR has the same pass mark, 100 MΩ, at every level. What changes is cleaning: L must pass uncleaned, M may pass cleaned or uncleaned, and H is tested cleaned [5]. So a flux that fails SIR even after cleaning doesn't drop to a lower grade. It doesn't qualify.

**Halide limits** (% by weight of flux solids, J-STD-004B Amendment 1 [3]):

| Activity | Digit 0 | Digit 1 |
|---|---|---|
| **L** | < 0.05% | < 0.5% |
| **M** | < 0.05% | 0.5–2.0% |
| **H** | < 0.05% | > 2.0% |

- A flux with 0.8% halide can't be L1, however well it does on copper mirror.
- Low halide doesn't guarantee low activity. ROM0 and ROH0 both exist.
- The percentage is of the **flux solids**, not of the whole paste. Don't compare it with a ppm figure for the paste.
- "0" doesn't mean zero, and halide-free doesn't mean halogen-free. A bound halogen isn't a halide ion ([[rol0-vs-rol1-flux-designator]]).

[[back-to-the-basics-flux-mte-solutions-inc]] simplifies all this by implying copper mirror alone decides the activity level. The real standard combines several tests ([[FluxClassification]]).

## 4. Practical use: a ROL0 spec vs. a ROL1 paste

When a reliability customer (for example, medical) whose spec says ROL0 is offered a ROL1 paste, the corrosion and SIR results matter most. They test exactly the risk the spec worries about, which is residue left on the board doing damage in humid service.

An L rating classifies the material. It doesn't prove field reliability on the customer's board, for ROL0 or for ROL1. A deviation request should come with:
- SIR, electrochemical migration and corrosion test results
- The measured halide content, and whether it's a percentage of flux solids
- Which J-STD-004 revision the paste was tested to. The halide test has changed between revisions, so an older ROL0 can test as ROL1 today. Warton shows this for some of its cored wires, but doesn't say the formulas stayed the same ([[j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder]]).
- A trial on the customer's own boards and reflow profile

J-STD-001D §3.3 allows L0 and L1 fluxes of rosin, resin or organic composition, except that **organic L1 can't be used for no-clean soldering** ([[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]]). Revision D is old (ANSI now lists J-STD-001J, 2024), so check the revision the customer builds to. Either way, a stricter customer spec overrides it. Using ROL1 against a ROL0 spec is a deviation that only the customer can approve.

## Open conflict

- **Does the J-STD-004 halide test catch bound halogens in solder paste?**
  - **Yes, by heating:** Warton says the 2011 change heats the sample so bound halogens break down as they do in soldering ([[j-std-004b-cored-solder-flux-flux-cored-lead-lead-free-solder]]), but it describes cored wire. [[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]] says the same more generally, without showing the method.
  - **Not reliably:** IPC-TM-650 2.3.28.1 (June 2004) melts cored wire, but only soaks paste for about 16 hours at 80 °C in water and alcohol, far below reflow temperature [4]. Indium says the test is run on unheated flux, citing 004C [7].
  - **Until it's settled:** don't tell a customer that a "0" on a paste rules out bound halogens. If they need to know, ask for a separate halogen test (EN 14582).

## Resolved conflict

- **What "0" means for halide content:** both figures are right, for different revisions. 0.0% is the limit in the 1995 original [5], and it's what the EPTAC slides show ([[flux-classification-part-1-interpretation-of-j-std-001-and-j-std-004-regarding-fluxes-eptac]]). **Below 0.05% of flux solids** is the limit in J-STD-004B Amendment 1 [3], and Indium gives the same figure for 004C [7].

## Corrections (2026-12-12, from an external fact-check)

- Halide content no longer "sets the digit, not the letter." The limits differ for L1, M1 and H1.
- Minor and major corrosion are now defined separately. The old text listed discoloration, spots and pitting together.
- Test tolerances were added. The reviewer quoted ± 3 °C and ± 5% RH for the corrosion test, but that's what the chamber must be capable of. The test runs at ± 1 °C and ± 2% RH.
- The "viewed against a white background" step was removed because it isn't in 2.3.32D.
- "The current method heats the sample" is now an open conflict for paste.
- The reviewer called the "worst result decides" rule misleading. It was kept because the 1995 standard states it, and the SIR limit was added.
- The J-STD-001D organic L1 exception was added.

## External references (not ingested)

1. [IPC-TM-650 2.3.32D, Copper Mirror Method](https://www.electronics.org/sites/default/files/test_methods_docs/2.3.32d.pdf), June 2004
2. [IPC-TM-650 2.6.15C, Corrosion, Flux](https://www.electronics.org/sites/default/files/test_methods_docs/2.6.15c.pdf), June 2004
3. [J-STD-004B with Amendment 1, IPC preview](https://www.electronics.org/TOC/J-STD-004BwAm1.pdf), Table 1-1, November 2011
4. [IPC-TM-650 2.3.28.1, Halide Content of Soldering Fluxes and Pastes](https://www.electronics.org/sites/default/files/test_methods_docs/2.3.28.1.pdf), June 2004
5. [J-STD-004, January 1995](https://www.scribd.com/document/1073959504/J-STD-004), §3.2.3.1, Table 2 and §4.7.5. This is a third-party upload, not a controlled copy.
6. [AIM Solder, "Solder Flux Classification"](https://www.aimsolder.com/blog/solder-flux-classification-how-to-decode-rol0-and-more/), March 2025
7. [Indium, "Halide Free vs. Halogen Free"](https://www.indium.com/blog/halide-free-vs-halogen-free-a-refresher/), July 2024

## Related

- [[FluxClassification]], [[FluxChemistry]], [[IPC]]
- [[rol0-vs-rol1-flux-designator]]: what the 0 / 1 digit means and how to answer a ROL0 customer.
- [[flux-oxide-removal-vs-prevention]]: what the flux activators actually do chemically.
