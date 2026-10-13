# Calibration Kit Protocol

The calibration kit is the key to ADEPT's translatability: a cheap, **label-free** set of reference slides that characterises an instrument in roughly 30 minutes, with no annotated tissue required. The same physical kit is imaged on every instrument in the fleet, so all instruments share one reference scale.

## Kit contents

| Item | Purpose |
| --- | --- |
| Pure-haematoxylin slide | Measures the instrument's haematoxylin stain vector (a uniformly, moderately stained section, H only) |
| Pure-eosin slide | Measures the eosin stain vector |
| Blank slide | Glass + mounting medium + coverslip, no tissue — gives the illumination flat-field and white point |
| Resolution target | USAF-1951 or Ronchi ruling — gives the focus reference and the µm-per-pixel scale |
| H&E control slide (optional) | A cross-check: unsupervised stain-vector estimation on it should agree with the kit-derived vectors |

## Acquisition (summary)

1. Warm up the illumination; fix exposure, gain, and white balance for the session and record them.
2. **Blank:** several fields at different stage positions, never saturated (brightest pixel below ~95 % of full scale — saturation silently corrupts both the flat-field and the stain vectors).
3. **Pure-H and pure-E:** two to three fields each in uniformly stained regions.
4. **Resolution target:** one field at best focus.
5. Save losslessly under a fixed file-naming convention, with acquisition metadata.

## What is derived

- **Flat-field** `I₀(x, y)`: the median of blank frames, lightly smoothed to suppress dust while preserving the vignetting profile, kept in absolute units so a corrected blank reads ≈ 1.0 everywhere.
- **Stain matrix**: the dominant optical-density direction of each single-stain slide.
- **Per-stain gains**: scale factors anchoring this instrument's concentration scale to the fleet's shared reference.
- **Focus reference**: the contrast-normalised sharpness of the target at best focus — the "100 % sharp" that the focus criterion measures against on this instrument.

## Acceptance and stability

A calibration is accepted only when it passes the **paired-slide verification**: a set of physical H&E slides imaged on this instrument and on an already-calibrated one must agree in canonical space — the between-instrument variation smaller than within-instrument slide-to-slide variation, with confidence bounds. Re-running the kit later quantifies **drift** (stain-vector angle, flat-field non-uniformity, focus reference), which defines when a deployed instrument needs re-calibration.

The full step-by-step protocol, with acceptance thresholds, is released openly alongside the datasets at each milestone.
