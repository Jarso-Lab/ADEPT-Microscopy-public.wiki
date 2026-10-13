# Data Governance and Ethics

## Patient privacy

No patient-identifiable information is captured, stored, or transmitted through any open layer of the project. Slide identifiers in research data are project-internal codes; no names, dates of birth, or hospital numbers appear in repositories, experiment logs, or file names. Patient images and clinical labels live in access-controlled storage governed by the project's institutional ethics approvals, and any use of archived clinical diagnoses (Phase 3) proceeds only under the corresponding approved protocol.

## The human stays in charge

ADEPT is a **triage layer**, by design and by claim: it decides whether a slide is readable and in what order material deserves expert attention. It renders no diagnosis, and every output the system produces is framed for — and consumed by — a qualified pathologist who makes the clinical call.

## Label integrity

Reference labels are trusted only after inter-rater agreement among annotating pathologists clears κ ≥ 0.75, with documented adjudication of disagreements. Labels attach to the physical slide and are frozen before model training; evaluation data splits are locked and never edited after a result has been reported.

## Open science

The project releases openly, on Zenodo, at scheduled milestones: the annotated multi-instrument dataset (de-identified, approved for release by the clinical leads), the calibration-kit and onboarding protocols, the analysis pipeline, and validated model weights — complete enough that any site, with any microscope, can calibrate, check itself against the published operating envelope, and decide whether the system is good enough for its conditions. Code is MIT-licensed; data and weights carry their own licenses at release.
