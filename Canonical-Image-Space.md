# Canonical Image Space

A model that works only on the microscope it was trained on does not solve the deployment problem — it relocates it. ADEPT's central design principle is **multi-instrument translatability**: separate what is instrument-specific from what is not, pay the instrument-specific cost once per microscope, and train a single classifier that never sees raw instrument colour.

## The idea

1. **Calibrate once.** Each microscope is characterised with a cheap, label-free [calibration kit](Calibration-Kit-Protocol), yielding a per-instrument profile: a stain-deconvolution matrix, spectral correction factors, an illumination flat-field, and a focus reference.
2. **Map into canonical space.** Every image is transformed by that profile into a shared representation — canonical stain concentrations — before any measurement or learning happens.
3. **Train and freeze one classifier** in canonical space.
4. **Measure translatability** rather than assume it: the same physical slides are imaged on several instruments, and models are validated with entire instruments held out of training ([Validation Methodology](Validation-Methodology)).

Onboarding a new microscope then costs a **calibration session, not a retraining project** ([New Instrument Onboarding](New-Instrument-Onboarding)).

## The mapping

```
raw RGB ──(÷ flat-field, the background intensity I₀(x,y))──► transmittance
        ──(Beer–Lambert)──► optical density
        ──(deconvolve with the INSTRUMENT's stain matrix)──► H & E concentrations, instrument units
        ──(× per-stain gain from the kit)──► H & E concentrations, canonical units
        ──(re-render with the CANONICAL stain matrix)──► canonical RGB, for models that expect colour images
```

The per-instrument quantities are estimated from the kit alone: the stain matrix from the dominant optical-density directions of pure-haematoxylin and pure-eosin slides, the flat-field from blank-slide frames kept in absolute units (so a corrected blank is ≈ 1.0 everywhere and white balance is absorbed into it), the per-stain gains by anchoring the kit's concentrations to a common reference scale, and the focus reference from a resolution target — measured with the same contrast-normalised sharpness metric the focus criterion uses, so "sharp" always means *relative to what this instrument can achieve*.

## Why not per-image stain normalisation?

Popular stain-normalisation methods (Macenko, Vahadane) re-estimate colour from every image, which entangles the instrument's spectral response with the slide's actual staining — and would quietly "fix" genuinely badly stained slides that the system is supposed to flag. Calibration separates the two: the instrument's contribution is measured once from known reference materials, while each slide's true staining survives the mapping and remains measurable. Normalisation methods remain useful as comparison baselines in the cross-instrument experiments.

## A falsifiable claim

The canonical space is not taken on faith. The design claim is tested directly: **after calibration, the variation between instruments imaging the same physical slide must be smaller than the slide-to-slide variation within one instrument.** Paired acquisitions of identical slides across instruments make this a measurable ratio, reported with confidence intervals, before and after calibration.
