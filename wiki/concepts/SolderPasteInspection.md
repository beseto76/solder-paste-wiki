---
title: "Solder Paste Inspection (SPI)"
type: concept
tags: [smt, spi, quality-control, metrology]
sources: [43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-, e39-s05-03-timothy-o-neil-pdf, ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots, solder-paste-inspection-spi-a-complete-guide-to-process-control-in-smt-assembly, solder-paste-wikipedia, the-perfect-solder-paste-mycronic]
last_updated: 2026-09-19
---

# Solder Paste Inspection (SPI)

## Definition
An automated, laser-based 3D measurement system used immediately after stencil printing to check the thickness, area, volume, and regularity of deposited solder paste against a specification, before boards proceed to component placement. Its purpose is to catch systematic and random printing errors early, before more costly post-reflow defects occur.

## Key Aspects
- Measures via a "reference scan" of the bare board to establish reference plane and pad-height peaks, then measures paste height on top; solder thickness = paste height − pad height.
- **Known measurement artifact**: on solder-mask-defined (SMD) pads (no clearance between mask and pad), the SPI algorithm — designed around non-SMD (NSMD) pad geometry — misidentifies the mask height as pad height, producing a systematic ~0.01 mm underestimate of paste thickness on SMD pads relative to NSMD pads. SPI specs need an offset correction (= mask thickness − pad thickness) for SMD pads.
- **Specification setting**: nominal solder thickness spec should account for solder mask + legend ink thickness (found to average 0.038 mm in one study) added to stencil thickness, not stencil thickness alone.
- Historically, inspection criteria (e.g., ±70% of stencil thickness) were set subjectively/arbitrarily by industry convention; [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]] argues specs should instead be derived from correlation with actual post-reflow defect rates and a cost-of-poor-quality (CoPQ) model — e.g., fitting a Weibull distribution to solder-volume data with/without shorts, then choosing the upper spec limit (USL) that minimizes total cost (false-alarm cost + escape cost).

- **Measurement threshold tuning**: production SPI typically uses a 30-40 µm measurement threshold to filter noise from PCB topography (silkscreen, mask-over-trace, etc.); on a test vehicle designed to minimize such noise, [[e39-s05-03-timothy-o-neil-pdf]] used a tighter 15 µm threshold to improve sensitivity for detecting subtle print-behavior variation in controlled DOE testing.
- The SMD/NSMD deposition gap has at least two distinct contributing causes: the SPI algorithm artifact described above, and a separate, physically real gasketing/pump-out effect whereby NSMD (copper-defined) pads at 1:1 aperture:pad ratio genuinely deposit more (and more variable) paste than SMD pads ([[e39-s05-03-timothy-o-neil-pdf]]) — both push measured/actual volume in the same direction and should not be conflated when diagnosing a specific line's numbers.

- **Architecture variants**: SPI can be a standalone downstream machine (as in [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]] and [[e39-s05-03-timothy-o-neil-pdf]]), or an inline vision system built directly into the automatic printer, performing 2D coverage checks (too little paste risks a bad joint; too much risks slump/bridging) and optional 3D height checks immediately after each print stroke, before the board is released to the next machine ([[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]]).

- **Underlying 3D-imaging principle**: production SPI systems (standalone or inline) use structured-light projection or laser-triangulation scanning to build a full 3D height map of each paste deposit at high point-density, then compare it to CAD/Gerber target data — see [[solder-paste-inspection-spi-a-complete-guide-to-process-control-in-smt-assembly]]. Named vendors of such systems include Koh Young, CyberOptics, GOEPEL electronic, Test Research Inc., Parmi, and Delvitech (inline); VisionMaster Inc. and Sinic-Tek (offline) — [[solder-paste-wikipedia]].
- **General workflow**: (1) stencil print → (2) automatic PCB transport to SPI (minimizes handling error/paste deformation before measurement) → (3) 3D imaging/measurement → (4) comparison against CAD/Gerber data → (5) defect classification and operator feedback (insufficient volume, excess paste, offset prints, bridging, shape deformation).
- **Illustrative tolerance figures**: paste height ±20% of target, paste area ±25% of target ([[solder-paste-inspection-spi-a-complete-guide-to-process-control-in-smt-assembly]] — note this source's parameter table was truncated in the raw scrape; treat as a partial, non-authoritative reference alongside the CoPQ-derived spec-setting methodology above).

- **Pad-referenced 3D SPI and closed-loop repair for jetted paste** (added 2026-09-19, [[the-perfect-solder-paste-mycronic]]): Mycronic's PI series uses 360° Moiré projection with the actual copper pad surface as z = 0 regardless of mask thickness or warpage (0.1 µm height resolution); this is the vendor's answer to the height-reference problem behind the SMD/NSMD artifact above (an untested claim). Jetted deposits are flatter than stencil deposits at equal volume, and expected volume must be computed from the jet program (per-pad reduction ratios) rather than stencil aperture Gerber data × thickness. SPI can pass board ID plus missing-paste location/volume back to the jet printer for automatic top-up, either in a high-mix repair loop or as jet add-ons on a high-volume line with a second SPI. See [[SolderPasteJetting]].

## Connections
- [[SolderPasteJetting]] — inspection and repair loop for jetted deposits.
- [[StencilPrinting]] — SPI is the inspection step immediately following stencil printing (whether standalone or inline).
- [[PostReflowDefects]] — the intended predictive target of SPI specs; this source found SPI-measured deposition correlates well with solder shorts but poorly with tombstoning/opens in its dataset.
- [[SolderPaste]] — SPI's 3D-imaging role in verifying paste deposition before defects downstream.

## Sources
- [[43-thesolderpasteprintingprocess-criticalparameters-defectscenarios-specifications-andcostreduction-]] — SPI measurement methodology, SMD/NSMD offset artifact, CoPQ-based specification derivation.
- [[e39-s05-03-timothy-o-neil-pdf]] — SPI measurement-threshold tuning for high-fidelity DOE testing; corroborates a real (non-artifact) gasketing cause for the SMD/NSMD volume gap.
- [[ipc-smt-paste-printing-process-ipc-610-common-smt-paste-printing-defects-and-trouble-shoots]] — describes inline 2D/3D print verification built into automatic printers as an SPI architecture variant.
- [[solder-paste-inspection-spi-a-complete-guide-to-process-control-in-smt-assembly]] — general SPI workflow, imaging principle, and partial tolerance figures.
- [[solder-paste-wikipedia]] — named commercial SPI vendors and general 3D-imaging description.
- [[the-perfect-solder-paste-mycronic]] — pad-referenced 3D SPI for stencil- and jet-printed deposits; closed-loop repair (vendor article).
