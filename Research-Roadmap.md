# Research Roadmap

The computational research arc runs across three sequential phases, each building on validated output from the last. Datasets, protocols, and model weights are released openly on Zenodo at scheduled milestones.

## Phase 1 — Calibration, canonical space, and the adequacy classifier

Builds the foundation: per-instrument calibrations derived from the label-free kit; the [canonical image space](Canonical-Image-Space) they define; the [five criterion modules](The-Five-Adequacy-Criteria) with their instrument-invariance verification; and the integrated adequacy classifier (B1 vs B2+ with reason codes), validated against the expert reference standard on every instrument, with a per-criterion ablation showing which criteria carry the adequacy signal.

**Headline question:** does the system agree with the expert — on more than one microscope?

## Phase 2 — Cross-instrument generalisation and system integration

Measures how performance travels: leave-one-instrument-out validation quantifies the cross-instrument and cross-site gaps; a controlled multi-arm experiment decides between per-instrument, pooled, canonical-space, and foundation-encoder architectures; the operating envelope is mapped along stain, focus, and illumination stress axes and widened with normalisation and adaptation. The result is integrated behind a stable inference interface, with automated review packages and the documented [new-instrument onboarding protocol](New-Instrument-Onboarding). The annotated multi-instrument dataset is released.

**Headline question:** does the agreement survive an instrument the models have never seen — and over what range of conditions?

## Phase 3 — Malignancy-suspicion triage

Upgrades region-of-interest ranking from adequacy-driven to **diagnosis-informed**: a malignancy-suspicion score trained by multiple-instance learning from archived clinical diagnoses (labels attach to the slide; the evidence is tile-level), so the tiles sent first are the tiles the expert would look at first. Its distinctive validation is **attention anchoring** — measuring whether the model's top-ranked tiles land where pathologists actually looked, and whether that attention stays on the same tissue when the same slide is imaged on a different instrument.

**Headline question:** can the queue be ordered by diagnostic promise — on any calibrated instrument — while the diagnosis remains the pathologist's?

**Explicitly out of scope** for all phases: Nottingham grading, mitotic counting, and histological subtype classification.
