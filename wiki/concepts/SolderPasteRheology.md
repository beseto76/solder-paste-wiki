---
title: "Solder Paste / Flux Rheology"
type: concept
tags: [rheology, viscosity, non-newtonian, stringing, bridging]
sources: [rehology-wetting-characterizations-flux-smta-pdf, solder-paste-wikipedia, precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding, optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]
last_updated: 2026-10-04
---

# Solder Paste / Flux Rheology

## Definition
The study of how solder paste and flux flow and deform under stress. Both are typically non-Newtonian fluids whose viscosity depends on shear rate, deformation history, and thermal history — critical for predictable stencil printing behavior.

## Plain-language basics
- **Viscosity** is resistance to flow: honey has high viscosity, water low.
- **Shear** is layers of a material sliding past each other, as when the squeegee pushes and rolls the paste. **Shear rate** is how fast that sliding happens (s⁻¹). Low shear is slow or no movement, like paste sitting on a pad. High shear is fast, forced movement. See the shear-rate ranges for printing, dispensing and jetting below.
- **Newtonian vs. non-Newtonian**: a Newtonian fluid, like water or oil, has the same viscosity however fast it's stirred. Paste and flux are non-Newtonian: viscosity changes with shear rate, with how they've been worked before (kneading thins them), and with temperature history.
- **Why that's useful**: paste thins under the squeegee so it fills the apertures, then thickens at rest so the deposit holds its shape, much like toothpaste flows when squeezed but stands on the brush. The ratio of at-rest to worked viscosity is the thixotropic index (see below).
- *The toothpaste analogy and the rheometer descriptions below are general explanation, not taken from the sources.*

## Key Aspects
- **Low shear-rate viscosity workable window**: this is how thick the paste is while the stencil lifts off and while the deposit sits on the pad.
  - **Too high (stiff, sticky): stringing.** The paste stretches into strings instead of breaking cleanly as the stencil pulls away. When the strings snap, they can pull solder spheres off the deposit, leaving stray solder balls.
  - **Too low (runny): over-spread and bridging.** The deposit slumps until it touches the neighboring deposit and melts into a short during reflow. This is the rheological root cause behind the volume/area-driven bridging mechanism reported in [[PostReflowDefects]].
- **High shear-rate viscosity and how to measure it**:
  - A standard **parallel-plate rheometer** sandwiches paste between two discs, spins the top one, and measures how hard it is to turn.
  - Paste is mostly metal by weight, so at high spin speeds it fractures and is flung out from the plate edges. Less paste between the discs makes turning easier, so the instrument reads a **falsely low** viscosity. The jetting source saw this cohesion failure above about 10 s⁻¹.
  - A **capillary rheometer** pushes paste through a narrow tube at a controlled rate and measures the pressure needed. The paste is confined and can't escape, so the reading stays valid at high shear rates.
- **Extensional viscosity / break-time**: stringing is a stretching problem, so it's tested by stretching. A capillary-breakup extensional rheometer pulls a paste sample apart and times how long it takes to snap. Pastes with long break times at a 10 mm/s pull speed were the ones that strung in production; at 1 mm/s break times dropped dramatically, with correspondingly less stringing. So stencil release speed and the paste's stretching behavior together set the stringing risk.
- **Kneading**: reduces flux viscosity and improves print consistency; standard pre-print practice.
- **Pot life / storage temperature**: paste viscosity increases with aging, and more sharply at higher storage temperature (e.g., 40 °C vs. 25 °C over 48 h) — relevant to the shelf-life/handling guidance in [[SolderPaste]].
- **Viscosity hysteresis**: shear-rate up-ramp vs. down-ramp curves differ (peak viscosity at very low shear rate on the up-ramp, monotonic increase with decreasing shear rate on the down-ramp), reflecting solder-sphere/flux structural interactions that break down and only partially recover during shearing.

## Rheology across deposition processes (added 2026-09-19)
- **Shear-rate regimes** ([[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]], Hagen–Poiseuille for 7.4 g/cm³ paste): stencil printing ~1–10 s⁻¹; needle dispensing 10 to several hundred s⁻¹; jetting through thin nozzles >10³ s⁻¹ (≈20,650 s⁻¹ for a 0.1 mm bore at 15 mg/s); <1 s⁻¹ in the feed hose. Table 1 there shows shear rate rises steeply as bore shrinks.
- **Flux fraction governs processability**: printable pastes carry the least flux (~52 vol%); dispensable/jettable pastes 55–62 vol%, giving much lower viscosity at low shear. Adding flux to a printable paste made it dispensable without clogging even though viscosity did not fully match the dispensable paste.
- **Thixotropy in use**: a jettable paste's viscosity fell slowly and continuously under sustained shear over 30 min (10 °C and 25 °C tests), whereas 45 min of moderate up-down-up shearing barely changed it; the source ties this to flux/flux–solder interactions. Above ~10 s⁻¹ paste cohesion failed in a parallel-plate rheometer; filament-breakup tests did not correlate with jettability.
- **Powder size and other effects** ([[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]]): viscosity rises as powder gets finer; **slump** depends on metal load (low load slumps, high load has high yield stress and poor fill/release); **tack** increases with finer powder yet must stay low enough for aperture release; stencil life of 4–8 h is typical, shortened by oxidation-driven thickening at finer powder sizes.
- Flux homogeneity (removing bubbles/abnormalities) improves transfer efficiency at ~100 µm apertures.
- Unsupported claim: the uncited [[deep-research-report-advanced-solder-paste-technology-powder-metallurgy-chemical-classification-rheo]] cites stencil-paste viscosities of 400,000–800,000 mPa·s and calls jetting pastes "lower… under 2,000,000 mPa·s" — internally inconsistent; 2,000,000 mPa·s is an [[Essemtec]] valve capability.

## Named Rheological Properties (per IPC/industry terminology)
Per [[solder-paste-wikipedia]], the following named properties are the standard vocabulary for describing paste rheological performance, complementing the empirical shear/extensional-viscosity measurements above:
- **Viscosity** — resistance to flow; manufacturer-published, but in-house testing is often needed to judge remaining usability after a period of use.
- **Thixotropic index** — ratio of at-rest viscosity to "worked" (sheared) viscosity; squeegee shear drops viscosity for aperture flow, then it recovers at rest to resist post-print spreading. Formalizes the empirical viscosity-hysteresis behavior already characterized above.
- **Slump** — a deposit's tendency to spread after application; the formal name for the phenomenon behind the stringing↔bridging risk window described below.
- **Working life** — time paste can remain on a stencil without its printing properties being affected.
- **Tack** / **tack life** — a paste's ability to hold a placed component before reflow; tack life is the time paste can be exposed to atmosphere without significant tack-property change.
- **Response-to-pause (RTP)** — variation in deposited paste volume as a function of number of prints and pause time between them; large RTP variation is a direct cause of end-of-line shorts/opens, and a good paste minimizes it.

## Connections
- [[SolderPaste]] — rheology is a core material-performance property of the paste.
- [[StencilPrinting]] — printing behavior (release, spread, aperture fill) is directly governed by paste rheology.
- [[PostReflowDefects]] — the stringing↔bridging viscosity window is the mechanistic link between paste rheology and these downstream defects.
- [[WettingBehavior]] — a separate but related material characterization axis (surface interaction vs. bulk flow behavior).
- [[StorageHandling]] — viscosity increase with age/storage temperature is the mechanism behind shelf-life and pot-life limits.
- [[SolderPasteJetting]] — jetting/dispensing rheology demands.
- [[SolderPowderParticleSize]] — powder-size effects on viscosity, slump, tack.

## Sources
- [[rehology-wetting-characterizations-flux-smta-pdf]] — shear and extensional viscosity characterization methods for flux and solder paste, and their process implications.
- [[solder-paste-wikipedia]] — standard named-property vocabulary (viscosity, thixotropic index, slump, working life, tack, response-to-pause).
- [[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]] — shear-rate regimes and flux-fraction effects for printing vs. dispensing vs. jetting.
- [[optimizing-type-7-solder-paste-formulation-and-compatibility-with-assembly-technology-for-sub-75um-s]] — powder-size effects on viscosity, slump, tack, stencil life.
