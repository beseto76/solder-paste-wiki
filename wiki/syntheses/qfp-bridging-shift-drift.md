---
title: "Diagnosing 0.5 mm QFP Bridging That Worsens Over the Shift"
type: synthesis
tags: [bridging, slump, rheology, stencil-life, qfp, customer-case, troubleshooting]
sources: [e39-s05-03-timothy-o-neil-pdf, solder-paste-wikipedia, how-to-select-solder-paste-flux-pcbcart, optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s, solder-paste-storage-handling-best-practices-indium-corporation, 43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]
last_updated: 2026-12-13
---

# Diagnosing 0.5 mm QFP Bridging That Worsens Over the Shift

**Question answered:** A process engineer reports bridging on a 0.5 mm-pitch QFP. It isn't on every board and gets worse as the shift goes on. A new solder paste is "the only thing we changed last month." What should be asked before blaming or clearing the paste? What does a clean SPI plus a fresh-paste fix tell you? Does a 28 °C print room matter? What should be challenged, what should a lab compare, and what should the line do tonight?

## The clue to start from
"Worse as the shift goes on" invites the guess that the paste is drying out on the stencil. But drying thickens paste, and thicker paste bridges *less*. In one DOE, aged paste gave 0 bridges where fresh paste gave 17 at the same fine spacing ([[e39-s05-03-timothy-o-neil-pdf]], [[SolderPasteRheology]]). A rising bridge rate points to something *building up* or *thinning out* over the shift.

## 1. Questions to ask first
| Question | What it tells you |
|---|---|
| **Are bridges visible at SPI, or only after reflow?** | Wide or touching deposits at SPI mean a **printing** problem; bridging tracks printed volume and area at fine pitch ([[PostReflowDefects]], [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]]). Clean SPI with bridges after reflow means the deposit **spread later**. Also ask for the QFP's SPI area/volume trend across the shift. |
| **What resets it: an under-stencil wipe, fresh paste, or a break?** | Resets after a wipe: underside build-up and smear; check whether wipe interval and solvent were carried over from the old paste. Resets after fresh paste: the paste's behavior over its working life. Tracks the clock: room temperature. |
| **Same pins and same side every time? Depends on print direction?** | Same pins: local causes such as aperture damage, board support or gasketing at that spot. One print direction: squeegee or printer settings. Random across all fine-pitch parts: material or environment. |
| **What *exactly* changed with the paste?** | Powder type, metal content, stencil, program, wipe settings, environment. "Only the paste changed" is often untrue, and a confounded change can't be blamed on one factor ([[0201-tombstoning-diagnosis]]). Type 3 at 0.5 mm pitch is near its bridging limit ([[SolderPowderParticleSize]]); low metal load slumps more ([[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]]). |

## 2. The answers: clean SPI, fresh paste fixes it, room at 28 °C
- **Clean SPI, bridges after reflow means slump.** The print was correct, so the deposit spread *after* SPI: slump, a deposit losing its shape ([[SolderPasteRheology]], [[solder-paste-wikipedia]]). At 0.5 mm pitch there is only about 0.25 mm between deposits. *General knowledge, not yet sourced in the wiki:* it can happen at room temperature while boards wait (**cold slump**), or in preheat as the flux thins before the solder melts (**hot slump**), which is usually the larger contributor.
- **Clean SPI also rules out underside smear**, which would show at SPI. So the wipe hypothesis from step 1 is eliminated.
- **Fresh paste fixes it, so the problem is in the paste on the stencil.** That clears the stencil, printer settings, board, placement and profile, none of which change with fresh paste. What's degrading is the worked paste's ability to hold its shape, not its ability to print. The fix is temporary because fresh paste then goes through the same changes.
- **What's changing in that paste** (not drying, which would help):
  - **Shear thinning from continuous working.** Working paste lowers its viscosity ([[SolderPasteRheology]]). *General knowledge:* hours of squeegee rolling break down the internal structure that lets a deposit stand.
  - **Moisture uptake.** Flux absorbs water ([[how-to-select-solder-paste-flux-pcbcart]]), which thins it and also drives spatter and solder balls.
- **28 °C makes the slump hypothesis stronger**:
  - Paste viscosity depends on temperature and history ([[SolderPasteRheology]]), and paste is specified and handled for roughly 20–25 °C ([[StorageHandling]]). A warmer room means runnier deposits and a bead that thins faster.
  - The afternoon peak matches "worse as the shift goes on", and it coincides with the longest-worked paste.
  - Heat also speeds solvent loss, which thickens paste and would *reduce* slump. Bridging rises anyway, so the thinning effects win.

## 3. What to challenge, and what not to dismiss
**Challenge these, with data:**
- **"Only change, therefore cause."** Timing isn't mechanism. The evidence shows *how* it fails (working-life slump), not that the paste is defective.
- **The 28 °C print room.** It is above the paste's handling range and would push any paste toward slump.
- **Topping up instead of replacing.** Worked paste never leaves the stencil ([[StorageHandling]]).

**Don't dismiss this:** the new paste may really be the cause even if it is "in spec". The standard slump test checks fresh paste at standard conditions, pass/fail. It says nothing about paste after 8 hours of squeegee work at 28 °C. The property that would explain a new paste failing where the old one didn't is **slump resistance over working life at elevated temperature**: how fast structure recovers after shear, how much the flux thins with heat, moisture uptake, and metal load.

## 4. What a lab should compare
The old paste vs. the new paste **from the lot used on the line**, aged under that line's conditions:

| Test | What it settles |
|---|---|
| Viscosity at 22, 25 and 28 °C | Does the new paste thin faster with heat? |
| Simulated stencil day: continuous working at 28 °C and line humidity, sampled at 0/4/8 h for viscosity, structure recovery and moisture gain | Does the new paste break down or absorb water faster? |
| Cold and hot slump, fresh vs. 8 h aged, recording the **smallest gap that bridges**, not pass/fail | Real margin, not just compliance |
| Print and reflow on a 0.5 mm QFP pattern with the line's own profile, fresh vs. aged | Direct reproduction of the complaint |
| Metal content and powder size on both lots | Rules out an off-spec lot |

Viscosity, slump and working life are the documented paste properties ([[SolderPasteRheology]], [[solder-paste-wikipedia]]). The test plan itself is a recommendation, not taken from a source.

## 5. What to do on the line tonight
1. **Manage paste on the stencil.** Keep a small bead. Every 2–3 h, scrape off and discard the worked paste and add fresh. Don't top up over old paste, and don't return used paste to the jar ([[StorageHandling]]). Fresh paste is the one intervention already shown to work.
2. **Control the room, and log it.** Bring the print area to 23–25 °C. If that isn't possible tonight, log each hour: temperature, humidity, minutes since fresh paste, and bridges on that QFP. That separates the temperature effect from the paste-age effect.

**Change nothing else tonight**: no stencil, profile or printer changes, or the data can't be read ([[0201-tombstoning-diagnosis]]).

## Flagged as general knowledge (not yet sourced)
- Cold vs. hot slump, and hot slump being the larger contributor.
- Thixotropic structure breakdown under hours of continuous working.
- The standard slump test conditions (fresh paste, room temperature and a hot-slump step), and the 2–3 h replenishment interval.

## Connections
- [[SolderPasteRheology]], [[PostReflowDefects]], [[StorageHandling]], [[SolderPowderParticleSize]], [[StencilPrinting]], [[SolderPasteInspection]].
- [[0201-tombstoning-diagnosis]], [[cold-paste-condensation-solder-balling]], [[rol1-halides-vs-rohs]], [[snbi-laptop-not-drop-in]] — the other field cases.
