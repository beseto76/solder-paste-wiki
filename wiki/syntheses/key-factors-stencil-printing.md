---
title: "Key Factors in the Stencil Printing Process"
type: synthesis
tags: [stencil-printing, smt, process-parameters]
sources: [43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-, e39-s05-03-timothy-o-neil-pdf, ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots, rehology-wetting-characterizations-flux-smta-pdf, solder-paste-sierra-circuits, solder-paste-wikipedia, precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]
last_updated: 2026-10-04
---

# Key Factors in the Stencil Printing Process

**Question answered:** What are the key factors in the stencil printing process?

Stencil printing is where most SMT trouble starts — industry estimates cited across the wiki put **50-70% of all soldering defects** at this single process step [[StencilPrinting]] [[PostReflowDefects]]. The key factors fall into five groups:

## 1. Printing process parameters
- **Printing pressure**: higher pressure → *less* deposition, because excess pressure "scoops" paste back out of the aperture.
- **Squeegee direction/mechanics**: front vs. rear squeegee can deposit significantly different volumes purely from fixture/alignment differences, not a fundamental physical law.
- **Travel distance to the print start**: insufficient distance before the aperture leaves paste un-rolled and irregular, increasing variation.
- **Board-edge proximity**: fixture-induced gaps between stencil and board near the edges cause excess deposition there.
- **First-print effect**: the first ~2 boards after loading fresh paste under-deposit due to air blisters — test prints are recommended before a production run.

## 2. Stencil and aperture design
- **Aperture orientation**: apertures parallel to the print direction (0°) outperform 45° "vector print" — sharp corners at 45° impede paste release.
- **Aspect ratio** (aperture width ÷ stencil thickness) and **area ratio** (aperture area ÷ wall area): IPC-7525 recommends aspect ratio > 1.5 and area ratio > 0.66 for reliable release; higher ratios give more, less-variable transfer.
- **Aperture shape**: squares deposit the most volume but are the most variable (paste sticks in corners); circles are lower-volume with similar variability; "squircles" (rounded-corner squares) combine the best of both — higher volume, lower variability, especially after long pause times.
- **Pad definition**: how the pad's edge is formed changes how well the stencil seals around each aperture, and that changes how much paste lands ([[e39-s05-03-timothy-o-neil-pdf]]).
  - **The two pad types.** On an **NSMD** (non-solder-mask-defined, or copper-defined) pad, the solder mask opening is larger than the copper pad, so a small ring of bare board surrounds the pad and the copper alone sets the pad's edge. On an **SMD** (solder-mask-defined) pad, the mask overlaps the edge of the copper, and the mask opening sets the pad's edge.
  - **"1:1 aperture:pad ratio"** means the stencil opening is the same size as the pad, so the aperture's edge sits exactly over the pad's edge.
  - **Gasketing** is how tightly the stencil's underside seals against the board around each aperture, like a gasket. A good seal keeps paste inside the aperture.
  - **Pump-out** is paste squeezed out sideways under the stencil by squeegee pressure, where the seal is poor.
  - **Why NSMD gives more, less consistent volume.** At 1:1 on an NSMD pad, the aperture edge falls right at the copper edge, and just beyond it is the bare-board ring, a small trench with nothing flat for the stencil to seal against. Paste can be pushed out into that trench. The escaped paste adds to the deposit, so volume goes up. How much escapes changes from print to print with squeegee pressure, board support and alignment, so volume also varies more.
  - **Why SMD gives less, more consistent volume.** The mask surrounds the pad opening with a continuous flat surface, so the stencil seals on it all the way around. Paste stays inside the aperture, and the deposit is close to the aperture's own volume every time.
  - **Practical fix for NSMD:** make the aperture slightly smaller than the pad ([[solder-paste-sierra-circuits]]). The stencil edge then lands on top of the copper, and the copper's own surface forms the seal ring.
  - **Don't confuse this with SPI.** This is a real difference in how much paste is printed. It's separate from an SPI measurement error that makes SMD pads *read* low by about 0.01 mm ([[SolderPasteInspection]]). Both push SMD numbers below NSMD numbers, so separate the two when diagnosing a line's data.
  - *The trench-and-seal geometry above is an explanation of the source's "gasketing/pump-out" finding; the source itself does not describe the mechanism in this detail.*
- **Construction**: stencils are laser-cut, chemically-etched, or electroformed metal (brass, stainless steel, nickel), typically 4-12 mils thick, sometimes "stepped down" thinner locally for fine-pitch devices.

## 3. Solder powder / material selection
- **Powder mesh size** (IPC J-STD-005 Types 3-6, [[SolderPowderParticleSize]]): finer powder enables smaller apertures (the "5-Ball Rule": minimum aperture ≈ 5× the largest particle) but the practical gain from T4→T5 is modest and easily lost outside a tightly controlled process, while adding cost/supply-chain burden and oxidation risk.
- **Paste rheology** ([[SolderPasteRheology]], [[rehology-wetting-characterizations-flux-smta-pdf]]): rheology is the study of how a material flows and deforms.
  - **Viscosity** is resistance to flow: honey has high viscosity, water low.
  - **Shear** is what happens when layers of a material slide past each other, as when paste is pushed and rolled by the squeegee. **Shear rate** is how fast that sliding happens, in units of s⁻¹. "Low shear" is slow or no movement, like paste sitting on a pad. "High shear" is fast, forced movement. As a reference point, stencil printing runs at roughly 1–10 s⁻¹, needle dispensing at 10 to several hundred s⁻¹, and jetting above 1,000 s⁻¹ ([[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]]).
  - **Newtonian vs. non-Newtonian.** A **Newtonian** fluid, like water or oil, has the same viscosity no matter how fast you stir it. Paste and flux are **non-Newtonian**: their viscosity changes with shear rate, with how they've been worked before (kneading thins them), and with temperature history.
  - **Why that's useful for printing.** Paste thins when worked hard and thickens again at rest, like toothpaste: it flows out of the tube when squeezed but holds its shape on the brush. Under the squeegee it thins so it can flow into the apertures. Once printed, it recovers and holds its shape on the pad. The ratio of at-rest to worked viscosity is the **thixotropic index** ([[solder-paste-wikipedia]]).
  - **The low-shear window.** Low-shear viscosity is how thick the paste is when moving slowly or not at all, which is its state while the stencil lifts off and while it sits on the pad. It has to fall inside a workable range:
    - **Too high (too stiff and sticky): stringing.** As the stencil pulls away, the paste stretches into strings instead of breaking cleanly. When the strings snap, they can pull solder spheres off the deposit, leaving stray solder balls. Release speed matters: in break-time tests, pastes that stretched for a long time at a 10 mm/s pull speed were the ones that strung in production, and slowing to 1 mm/s cut both the break time and the stringing.
    - **Too low (too runny): over-spread and bridging.** The deposit slumps and spreads after printing until it touches the neighboring pad's deposit, and the two melt together into a short (a bridge) during reflow.
  - **Why high-shear viscosity needs a capillary rheometer.** The standard instrument is a **parallel-plate rheometer**: paste is sandwiched between two discs, the top disc spins, and the instrument measures how hard it is to turn. Solder paste is mostly metal by weight, and at high spin speeds it doesn't flow smoothly; it fractures and is flung out from the edge of the plates. With less paste between the discs, turning gets easier, so the instrument reads a falsely **low** viscosity. One source saw this cohesion failure above about 10 s⁻¹ ([[precision-jetting-of-solder-paste-a-versatile-tool-for-small-volume-production-imapsource-proceeding]]). A **capillary rheometer** instead pushes the paste through a narrow tube at a controlled rate and measures the pressure needed. The paste is confined and can't escape, so the reading stays valid at high shear rates.
  - *The toothpaste comparison and the description of how each rheometer works are general explanation, not taken from the sources.*
- **Handling/storage**: paste must be stirred to uniform consistency, has a shelf life, degrades on the stencil as alcohols evaporate, and pot-life viscosity rises faster at higher storage temperatures.

## 4. Squeegee mechanics
Blade hardness matters directly: a too-soft blade flexes into the aperture during the stroke and pulls paste back out ("scooping") instead of leveling it off.

## 5. Downstream consequence — why these factors matter
Printing-stage volume/area problems map onto specific post-reflow defects [[PostReflowDefects]]: **solder shorts/bridging** correlate with excess volume/area (worse at fine pitch, 70% of defects in one 23,000-PCB study); **tombstoning** correlates with the *difference* in volume between a component's two pads, not absolute volume; **solder opens**, by contrast, often trace to component solderability/lead coplanarity rather than printing at all.

## Sources
- [[StencilPrinting]]
- [[SolderPasteInspection]]
- [[SolderPasteRheology]]
- [[SolderPowderParticleSize]]
- [[PostReflowDefects]]
- [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]]
- [[e39-s05-03-timothy-o-neil-pdf]]
- [[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]]
- [[rehology-wetting-characterizations-flux-smta-pdf]]
