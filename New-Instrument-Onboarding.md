# New Instrument Onboarding

The claim made practical: **a site with a microscope the models have never seen can run ADEPT after a calibration session — no retraining, no new data collection.**

## What a new site needs

- The [calibration kit](Calibration-Kit-Protocol).
- A small set of physical H&E slides that have already been imaged on an existing calibrated instrument (the *paired verification set*).
- The released frozen classifier and the published operating envelope (the measured range of stain, focus, and illumination conditions over which the classifier is known to meet its targets).

## The onboarding steps

1. **Calibrate** — run the kit protocol; derive the instrument's profile.
2. **Verify the mapping** — image the paired verification set; confirm agreement in canonical space (between-instrument variation below within-instrument variation, with confidence bounds).
3. **Check conditions against the envelope** — compare the site's measured stain-vector angles, sharpness distribution, and illumination uniformity with the published operating envelope. If a condition falls outside it, the protocol says so **before** any clinical use: the site fixes the acquisition condition, or the instrument is flagged for inclusion in the next training round.
4. **Swap the front-end** — the calibration profile is the only thing that changes; the classifier, the output schema, the ROI actions, and the review packages are identical to every other deployment.
5. **Local acceptance run** — assess the paired verification set and compare against its existing reference labels as a spot check for gross failure.

## Why this matters

Conventional medical-imaging AI treats each new scanner or microscope as a data-collection and retraining project — a cost structure that excludes exactly the sites ADEPT is designed for. By making the instrument-specific work a 30-minute measured procedure with published pass/fail criteria, translatability stops being a promise and becomes a checkable property.
