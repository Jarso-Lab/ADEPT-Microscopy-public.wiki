# ADEPT — Automated Diagnostic-adequacy Evaluation and Prioritization of Tissue

**A closed-loop autonomous microscopy system for affordable breast-cancer telepathology in resource-limited settings, built on the ~$250 open-source [OpenFlexure](https://openflexure.org) microscope.**

In low- and middle-income countries, breast cancer is too often diagnosed late — not for lack of biopsies, but for lack of pathologists to read them. Telepathology is meant to close that gap, but it fails silently when the image that arrives is not good enough to read: a remote consultation on a non-diagnostic (B1) specimen wastes the scarcest resource in the system, consultant reading time. ADEPT decides **whether a slide is readable** and **where to look first**. The diagnosis itself remains, at every stage, the pathologist's.

## How the system works

1. **Low-magnification overview scan** of the whole core-needle biopsy slide.
2. **Adequacy assessment** against five formal criteria — [tissue, cellularity, staining, focus, and freedom from artifact](The-Five-Adequacy-Criteria).
3. **Closed-loop re-acquisition** — the assessment drives the stage, triggering re-scans or refocusing of poor regions.
4. **Targeted high-resolution capture** at the most diagnostically relevant regions, packaged with an adequacy report and a navigable mosaic for remote pathologist review.

## Wiki guide

| Page | What it covers |
| --- | --- |
| [System Architecture](System-Architecture) | The closed loop, the software's parts, and the output contract |
| [Canonical Image Space](Canonical-Image-Space) | Why ADEPT calibrates each microscope once and trains one frozen classifier |
| [The Five Adequacy Criteria](The-Five-Adequacy-Criteria) | What each criterion measures and why |
| [Calibration Kit Protocol](Calibration-Kit-Protocol) | The cheap, label-free kit that characterizes an instrument |
| [New Instrument Onboarding](New-Instrument-Onboarding) | Bringing an unseen microscope into service without retraining |
| [Validation Methodology](Validation-Methodology) | Reference standards, locked splits, leave-one-instrument-out, reporting standards |
| [Research Roadmap](Research-Roadmap) | The three research phases and what each delivers |
| [Data Governance and Ethics](Data-Governance-and-Ethics) | Patient privacy, label integrity, and open release policy |
| [Glossary](Glossary) | Terms used across the project |

## Project status

ADEPT is in active development by a Uganda–US collaboration spanning the Uganda Cancer Institute, Mulago National Referral Hospital, Makerere University, and Johns Hopkins BME. Annotated multi-instrument datasets, calibration protocols, and validated model weights are released openly on **Zenodo** at scheduled milestones; this public repository and wiki carry the system's design and methodology. Results appear here only once published.
