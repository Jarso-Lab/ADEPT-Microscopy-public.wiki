# Glossary

| Term | Meaning |
| --- | --- |
| **B-classification** | The UK NHSBSP reporting categories for breast core-needle biopsies: B1 (normal/non-diagnostic) through B5 (malignant). ADEPT's adequacy decision collapses this to B1 (inadequate) vs B2+ (adequate). |
| **B1 specimen** | A non-diagnostic biopsy — the costly case ADEPT exists to catch before it consumes remote consultant time. |
| **Canonical image space** | The shared representation all instruments map into after calibration; models only ever see canonical-space inputs. See [Canonical Image Space](Canonical-Image-Space). |
| **Calibration kit** | The label-free reference slides (pure-H, pure-E, blank, resolution target) that characterise one instrument. See [Calibration Kit Protocol](Calibration-Kit-Protocol). |
| **Stain deconvolution** | Separating an H&E image's optical density into haematoxylin and eosin concentration channels via the instrument's stain matrix. |
| **Flat-field** | The instrument's background intensity I₀(x, y), measured from blank slides; dividing by it removes vignetting and illumination non-uniformity. |
| **Paired acquisitions** | The same physical slides imaged on multiple instruments — the test bench that isolates instrument effects from tissue effects. |
| **LOIO** | Leave-one-instrument-out validation: each acquisition system is held out of training entirely and used only for testing. |
| **Locked split** | A train/validation/test partition, made at the physical-slide level, frozen before reporting and never edited afterwards. |
| **Operating envelope** | The measured range of stain, focus, and illumination conditions over which the frozen classifier still meets its diagnostic targets. |
| **Reason codes** | Machine-readable reasons for an inadequate call (no tissue, insufficient tissue, low cellularity, poor staining, out of focus, artifact types), mirroring pathologists' own vocabulary. |
| **ROI** | Region of interest — a slide region proposed for refocus, re-scan, or targeted high-resolution capture. |
| **MIL** | Multiple-instance learning: training from slide-level labels while the evidence is tile-level (Phase 3's suspicion score). |
| **Attention anchoring** | Validating that the tiles a triage model ranks highest are the regions pathologists actually used to make the call — and that this holds across instruments. |
| **TRIPOD-AI / STARD** | Reporting standards for prediction-model and diagnostic-accuracy studies that all ADEPT results follow. |
| **Cohen's κ** | Chance-corrected agreement statistic; used both to qualify the reference labels (inter-rater κ ≥ 0.75) and to report system-vs-expert concordance. |
| **OpenFlexure** | The open-source, 3D-printed, motorised microscope platform (~$250) ADEPT builds on. |
