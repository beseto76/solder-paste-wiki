---
title: "Why Sn42Bi58 Is Not a Drop-In for SAC305 on a Thin Laptop Board"
type: synthesis
tags: [sn-bi, low-temperature, laptop, warpage, drop-shock, hybrid-joint, customer-case]
sources: [sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism, the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi, properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process, drop-shock-behavior-of-low-temperature-solder-bga, low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb, improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in, crystals-11-00733-pdf, dispensing-jetprinting-solder-paste-mbo, 1-s2-0-s2238785425015303-main-pdf]
last_updated: 2026-10-24
---

# Why Sn42Bi58 Is Not a Drop-In for SAC305 on a Thin Laptop Board

**Question answered:** A laptop OEM's engineering manager is fighting BGA warpage on a thin motherboard. They want to switch from SAC305 to Sn42Bi58, drop the peak by about 70 °C, "and call it done." Why is it not a drop-in? What does bismuth do in the joint, and why does a laptop in particular raise concern?

## Short answer
The warpage benefit is real: reflow at 160–180 °C cut component warpage by 30–50% ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]). But plain Sn42Bi58 trades a warpage problem for a **brittleness** problem, and a laptop applies exactly the loads that brittleness can't take. The board's SAC-balled BGAs also mean the result isn't even a Sn42Bi58 joint: it is a **hybrid** joint that has to be designed and qualified on its own. Low-temperature solder can work in a laptop, which is where it was first used, but only with an enhanced alloy, a designed joint and requalification.

## 1. What bismuth does in the joint
- **It brings a brittle phase.** Eutectic Sn-Bi solidifies at 138–139 °C into ductile β-Sn plus a brittle Bi phase in a "two-phase lamellar microstructure". That structure is blamed for plain 42Sn-58Bi's confirmed "poor mechanical shock resistance" and "lower fatigue life" ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]], [[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]]).
- **It segregates and coarsens with heat.** Coarse Bi-rich phases form, and cracks follow them ([[improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in]]). After thermal cycling, plain Sn-58Bi joints broke by cleavage through Bi-rich grains and along the Bi/Cu₆Sn₅ boundary ([[crystals-11-00733-pdf]]). Fine Bi pins cracks; coarse Bi lets them run ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]]).
- **It is strong but not tough.** Sn-Bi is stronger in tension yet less ductile, so it absorbs less energy before cracking under drop, shock or bending ([[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]]). The baseline is about 66 MPa with 23% elongation ([[improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in]]). SAC305 drop performance is cited as about 4× that of SnBi (secondary citation in [[properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process]]).
- **Small amounts of Bi in the wrong place hurt.** 5–12 wt% Bi sharply reduces elongation. Bi reaching the package interface is linked to brittle package-side failures ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]]).

## 2. Why a laptop makes you nervous
- **It gets dropped.** Drop and shock are where Bi-bearing joints are weakest. In Intel's board-level drop tests, all-SAC joints beat every Bi-bearing construction ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]]). One LTS alloy was so brittle it had to be drop-tested at a lower pulse than SAC305 ([[drop-shock-behavior-of-low-temperature-solder-bga]]). Laptops were LTS's first application, so most LTS hybrid testing has been about shock and drop ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]).
- **The board flexes.** Keyboard pressure, chassis twist, hinge loads and handling bend a thin board, and corner BGAs take the strain. The thinness that causes the warpage also amplifies that strain. *No bend-test source for Sn-Bi is in the wiki yet; this point rests on the ductility data above.*
- **It runs hot near the BGAs that matter.** Sn-Bi melts at 138 °C, so at a CPU or VRM-adjacent joint temperature of about 85 °C it sits at about 0.87 of its absolute melting point (358 K / 412 K). SAC305 is at about 0.73. *That figure is calculated here, not sourced.* The iNEMI project treats homologous temperature as the key variable: it chose a −15/85 °C profile alongside 0/100 °C because 100 °C is near LTS melting onset, and it plans tests above 0.95 homologous ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]).
- **Thermal *cycling* is less of a worry than it looks, with the right alloy.** Plain Sn-58Bi is fatigue-limited ([[crystals-11-00733-pdf]]). In iNEMI's study, ductility-enhanced LTS alloys matched or beat SAC305 characteristic life under both profiles, with one exception ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]). **Sustained heat is a different matter (see 4b).** Cycling tests with short dwells don't cover long hours near the CPU under a heatsink load. *(Revised 2026-10-24: this bullet originally said drop and flex were "the real risks, not power cycling," which understated the hot-spot risk.)*

## 3. Why it's not a drop-in at the process level
- **The BGA balls are still SAC305, so the joints are hybrid.** At a 165–180 °C peak the SAC balls (217 °C) don't melt. Bi mixes only part way up the ball, leaving an unmelted SAC region over a Bi-rich region ([[HybridSolderJoints]]). Hybrid joints were the **weakest drop construction tested**, cracking at the solder/PCB-pad interface ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]]).
- **Mixing must be designed.** Mixing depends on peak temperature (about 35/55/85% at 180/195/205 °C) and paste volume, not time above melting ([[properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process]]). A paste:ball volume ratio of about 0.5 is the documented optimum. Too little paste gives PCB-side cracks; too much puts Bi at the package interface. This needs a stencil redesign, not just a profile change.
- **Hot tearing.** The unmelted SAC ball keeps the joint from collapsing, so package warpage on cooling can tear joints that aren't yet fully solid ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]]).
- **Lead anywhere is a hazard.** Sn-Bi-Pb forms a ternary eutectic at 95.3 °C (NIST, via [[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]]). This is consistent with Sn18Pb32Bi50 at 98 °C ([[dispensing-jetprinting-solder-paste-mbo]]). Leaded finishes, terminations and rework tools must be excluded.
- **Testing too soon misleads.** One LTS alloy's drop life was 33–80% lower right after reflow than after about a week at room temperature ([[drop-shock-behavior-of-low-temperature-solder-bga]]). Qualification timing has to account for this.

## 4. Follow-up questions
### 4a. The ball doesn't collapse: head-in-pillow, and how much paste to print
- **The defect**: warpage lifts package corners during reflow, so corner balls lose contact with their paste. That gives **head-in-pillow** (the ball rests on paste whose flux is spent) or a **non-wet open** (paste lifts off the pad with the ball) ([[PostReflowDefects]], [[WettingBehavior]]). iNEMI lists HoP, NWO and ball bridging as the warpage defects behind the move to LTS ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]).
- **Why it's worse here**: a SAC ball melts and collapses, sagging to close part of a warped corner's gap. A SAC ball on SnBi paste stays solid and acts as a standoff that prevents collapse ([[HybridSolderJoints]]). **Only the paste can close the gap.** Less warpage, but also less built-in tolerance for it.
- **Floor**: print enough to reach and wet a lifted corner ball. Below a paste:ball ratio of about 0.5, Intel saw poor joints and PCB-side cracks. Low mixing is cited (by analogy) as a hot-tearing risk ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]], [[properties-of-mixing-sac-solder-alloys-with-bismuth-containing-solder-alloys-for-a-low-reflow-temperature-process]]).
- **Ceiling**: too much paste puts Bi at the package interface, where 5–12 wt% Bi sharply cuts elongation, exactly where drop loads land ([[HybridSolderJoints]]).
- **So**: target a paste:ball ratio of about 0.5, and add volume only where warpage needs it (corners: larger apertures or a step stencil). Measure the warpage first. Confirm with X-ray and cross-sections at the corners. *Unsourced: the corner overprint, step stencil and warpage-measurement advice are standard practice no wiki source states. The wiki also doesn't link non-collapse to HiP directly; it covers each half separately.*

### 4b. Hot spots near the CPU: homologous temperature and creep
- **Numbers (calculated, not sourced)**, in kelvin (K = °C + 273.15): at 95 °C (368 K), Sn42Bi58 (412 K) sits at **0.89** of its absolute melting point. SnPb eutectic (456 K) sits at 0.81 and SAC305 (490 K) at 0.75. Dividing in Celsius (95/139 ≈ 0.68) badly understates it.
- **Relevance**: iNEMI picked a −15/85 °C profile because 100 °C is "close to the onset of the low temperature solder melting temperature", and it plans tests above 0.95 homologous ([[the-effect-of-thermal-cycling-profile-on-thermal-fatigue-performance-hybrid-homogeneous-resin-reinforced-lts-inemi]]).
- **Mechanism**: **creep**, slow permanent deformation under steady load, which becomes significant above roughly 0.5 of melting (general metallurgy). Laptop loads include CTE mismatch while hot and the **heatsink clamping force** (general knowledge). Add **Bi coarsening and faster IMC growth** with temperature ([[crystals-11-00733-pdf]], [[IntermetallicCompounds]]); coarse Bi lets cracks run ([[sn-bi-low-temperature-homogeneous-solder-joint-microstructure-reliability-and-failure-mechanism]]). Power cycling on top gives **creep-fatigue**: a slow, time-and-temperature failure, distinct from brittle drop fracture.
- **Gap**: no SnBi creep data in the wiki. Qualify a long high-temperature dwell, ideally under heatsink load, not just standard cycling.

### 4c. "More indium is better? Let's go to 3%."
- **No: indium has a window.** Ductility improved up to about 1.5% In, and the study (which went to 2.0%) found excess In weakens joints: "In is relatively soft, and excessive addition can easily have a negative impact on the strength of the solder joint" ([[improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in]]). 3% is untested here and past the peak.
- **It lowers the melting point** ([[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]]). Taken to the extreme, an In-rich SnBiIn system melts near 61–65 °C ([[1-s2-0-s2238785425015303-main-pdf]]). A lower melting point pushes the 95 °C hot spot even closer than 0.89 (see 4b). The size of the drop per percent of In is not in the wiki.
- **It adds cost** ([[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]]). Silver has the same kind of window: above about 1 wt% Ag, ductility falls.
- **Advice**: use the supplier's qualified ductile alloy and its drop and creep data, rather than tuning additives in-house.

### 4d. Legacy tin-lead terminations
- **Sn + Pb + Bi form a ternary eutectic at about 95 °C** (NIST: 95.3 ± 0.5 °C, via [[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]]; MBO lists Sn18Pb32Bi50 at 98 °C, [[dispensing-jetprinting-solder-paste-mbo]]). A SnPb termination is harmless in a SAC joint, but with SnBi paste the third ingredient is already in every joint.
- **Small amounts still matter**: the last liquid to freeze segregates to grain boundaries and the termination interface as a thin low-melting film. The bulk melts near 139 °C, but the boundaries weaken near 96 °C. *(Segregation mechanism: general metallurgy, not sourced.)* That is the same temperature as the 4b hot spot. Connectors also carry mating and cable loads.
- **Actions**: audit the BOM and the board finish (leaded HASL); convert to lead-free terminations, or solder those parts in a separate SAC step; dedicate stencils, squeegees and rework tools to SnBi ([[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]]). Route the RoHS question about SnPb terminations to the compliance team ([[rol1-halides-vs-rohs]]).

## What to tell the engineering manager
"Low-temperature solder can fix your warpage, but not by swapping in plain Sn42Bi58. You need four things:"
1. **An enhanced alloy, not plain eutectic.** Use Ag-modified SnBi (about 0.4% Ag; ductility falls above about 1%; indium no more than about 1.5%) or a supplier's ductile metallurgy, or consider a resin-reinforced paste ([[improvement-of-sn-bi-low-temperature-solder-paste-by-adding-ag-and-in]], [[low-temperature-solder-paste-a-practical-sn-bi-guide-jlcpcb]], [[crystals-11-00733-pdf]]).
2. **A designed joint.** For SAC-balled BGAs, set the paste:ball volume ratio near 0.5, with extra volume at warped corners to prevent head-in-pillow, and pick the peak for the target mixing. Long term, consider Sn-Bi-balled components for homogeneous joints, which outperformed hybrids in drop and in thermal-cycling predictability ([[HybridSolderJoints]]).
3. **Lead control** across finishes, terminations (including legacy SnPb connectors) and rework.
4. **Requalification on the real board.** Board-level drop and bend, thermal cycling at a profile that respects Bi-Sn's homologous temperature, and a long high-temperature dwell for joints near the CPU. Run drop tests after joints have stabilized.

## Open points
- No Sn-Bi bend-test or creep data in the wiki.
- No figure for how much each percent of In lowers the melting point.
- Numeric drop data (Intel Table 4) were not captured.
- The "SAC305 ≈ 4× SnBi in drop" figure is second-hand (Ribas et al., 2014).

## Connections
- [[LowTemperatureSolder]], [[HybridSolderJoints]], [[ReliabilityTesting]], [[ReflowSoldering]], [[PostReflowDefects]].
- [[qfp-bridging-shift-drift]], [[0201-tombstoning-diagnosis]] — other field cases.
