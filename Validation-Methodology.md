# Validation Methodology

ADEPT's credibility rests on how it is validated, not just on what it does. Every claim follows the same discipline.

## The reference standard

The ground truth for adequacy is the **expert pathologist's B-classification** (B1 non-diagnostic vs B2+ adequate), with reason codes. Labels attach to the *physical slide*, so one annotation serves every instrument that images that slide. Labels are trusted only after **inter-rater agreement clears Cohen's κ ≥ 0.75**, with disagreements adjudicated, before any classifier training begins.

## Locked, leak-free data splits

- Splits are made at the **physical-slide level** and inherited by every acquisition of that slide — the same tissue can never appear in training via one instrument and in testing via another.
- Splits are stratified by **site and instrument**, and **locked**: a split that has been reported on is never edited.
- Every reported number comes from the locked held-out test set.

## Leave-one-instrument-out (LOIO)

Deployment means microscopes the models have never seen, so generalisation is **measured, not assumed**: each acquisition system is excluded from training in turn and used only for testing. Because the paired-acquisition design images the same physical slides on every instrument, the comparison isolates the instrument effect from the tissue effect.

## Every number carries its uncertainty

All headline metrics — sensitivity, specificity, AUROC, and concordance (Cohen's κ) against the reference standard — are reported **with bootstrap 95 % confidence intervals**, overall and per instrument. Sensitivity dominates the design targets because the costly error is calling an inadequate slide adequate: that is the error that sends a non-diagnostic slide to a scarce remote pathologist.

## Performance budget

| Phase | Task | Targets |
| --- | --- | --- |
| Adequacy classification | Detect B1 (inadequate) specimens | Sensitivity ≥ 0.90 · Specificity ≥ 0.85 · AUROC ≥ 0.92 · κ ≥ 0.75 vs expert |
| Malignancy-suspicion triage | Rank slides and regions for expert review | Sensitivity ≥ 0.95 · Specificity ≥ 0.80 · AUROC ≥ 0.90 · top-tile hit-rate ≥ 0.80 vs pathologist-marked regions |

These thresholds are fixed by the clinical task, not by image conditions, and define the pass/fail lines for the operating envelope.

## Robustness and the operating envelope

Beyond average performance, validation characterises the **operating envelope**: controlled stress is applied along stain, focus, and illumination axes until a diagnostic target is crossed, and the boundary is recorded — before and after mitigation. The envelope, anchored against the variation observed in real deployment-setting slides, is what lets a new site check whether its conditions are inside the validated range.

## Reporting standards

All diagnostic-accuracy results are reported following **TRIPOD-AI** and **STARD**, from locked splits, with complete archives (data splits, calibrations, code, trained weights) released so that others can reproduce every metric. The system is a triage aid throughout: it ranks and flags; **it does not diagnose**.
