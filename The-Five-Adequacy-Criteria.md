# The Five Adequacy Criteria

ADEPT decomposes "is this slide readable?" into five separately measurable criteria, mirroring the reasons pathologists actually give when they classify a breast core-needle biopsy as non-diagnostic (B1). Each criterion is an independent module operating in [canonical space](Canonical-Image-Space), producing a value in physical units, a normalised score, and a pass/fail against a configured threshold. Decomposition keeps the decision inspectable: the classifier's output can always be traced back to which criteria failed, and an ablation can measure which criteria carry the signal.

| # | Criterion | What it measures | How |
| --- | --- | --- | --- |
| 1 | **Tissue** | Is there a biopsy core at all, and how much? | Connected-component core detection on the tissue mask; core count and total core length in µm (calibrated from the resolution target) |
| 2 | **Cellularity** | Are there enough cells to read? | Nucleus density per unit tissue area, from nucleus detection on the haematoxylin channel |
| 3 | **Staining** | Did the H&E preparation succeed? | The haematoxylin-to-eosin ratio of calibrated, **un-normalised** optical densities — measured before any mapping that would erase a true staining failure |
| 4 | **Focus** | Is the image sharp enough, where it matters? | A tile-wise, contrast-normalised sharpness map, expressed *relative to the instrument's own best achievable sharpness* (from its calibration), so the same threshold means the same thing on every microscope |
| 5 | **Artifact** | Is tissue obscured by preparation damage? | Detection of folds, air bubbles, crush, and desiccation, with a spatial mask, counting only artifact that affects tissue |

## From criteria to a decision

The five measurements are combined by a classifier into the adequacy decision — adequate (B2 or higher) versus inadequate (B1) — together with **reason codes** stating *why* a slide failed, in the same vocabulary pathologists use. The focus map doubles as the closed-loop control signal: tiles below the sharpness threshold become refocus/rescan targets before any high-resolution capture.

## Instrument invariance

Each criterion is required to measure **the slide, not the microscope**. On paired acquisitions — the same physical slide imaged on different instruments — each criterion's value must agree across instruments to within that instrument's slide-to-slide variability. This is verified quantitatively, per criterion, as part of validation.
