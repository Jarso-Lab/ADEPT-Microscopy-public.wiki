# System Architecture

ADEPT is a closed loop: **scan → assess → act → capture → package**. The computational system owns everything between an image arriving from the microscope and a review package leaving for the pathologist; a parallel hardware workstream owns the OpenFlexure stage, autofocus, and acquisition; a validation workstream owns the clinical reference standard.

```mermaid
flowchart LR
    A[Low-mag overview scan] --> D[Calibration front-end]
    D --> E[Canonical image space]
    E --> F[Five adequacy criteria]
    F --> G[Adequacy classifier<br/>B1 vs B2+ with reason codes]
    E --> H[ROI ranking]
    G --> H
    H -->|refocus / rescan| B[Stage controller]
    H -->|capture| B
    B --> C[Targeted high-res tiles]
    G --> J[Adequacy report]
    H --> J
    C --> K[Output package:<br/>report · mosaic · ranked tiles]
    J --> K
    K --> L[Remote pathologist]
```

## The one rule

**Raw instrument colour never reaches a model.** Every measurement and every learned model consumes inputs that have passed through the [canonical image space](Canonical-Image-Space). The single deliberate exception is the staining criterion, which reads calibrated but *un-normalised* optical densities — so that a true staining failure is not erased by the very mapping meant to remove instrument differences.

## Software organisation

| Component | Responsibility |
| --- | --- |
| Calibration | Turn a calibration-kit session into a per-instrument profile; map raw images into canonical space |
| Criteria | The five adequacy measurements, each an independent, inspectable module |
| Models | The adequacy classifier and region-of-interest ranking |
| Data | Slide registry, locked data splits, leave-one-instrument-out folds |
| Evaluation | Diagnostic-accuracy metrics with confidence intervals, instrument-invariance analysis, robustness sweeps |
| Pipeline | A stable inference interface (the calibration front-end is a swappable stage) and the output packages |

## The output contract

Every assessed slide produces a structured, versioned **adequacy report**: the decision (adequate B2+ vs inadequate B1), a probability, machine-readable **reason codes** mirroring the reasons pathologists give (no tissue, insufficient tissue, low cellularity, poor staining, out of focus, and four artifact types), the five criterion measurements, and a **ranked region-of-interest list**. Each region carries an action for the stage controller — `refocus`, `rescan`, or `capture_hr` — which is what closes the loop. The schema is designed to be *extended, never broken*: the later malignancy-suspicion score ([Research Roadmap](Research-Roadmap), Phase 3) arrives as optional fields that re-order the capture list without changing any existing consumer.

## Closed-loop behaviour

Tissue tiles whose relative sharpness falls below threshold become `refocus`/`rescan` targets and are ranked first, so image-quality problems are fixed before high-resolution capture spends time on them. The best tissue tiles — by tissue presence, cellularity, and sharpness — become `capture_hr` targets, in rank order.
