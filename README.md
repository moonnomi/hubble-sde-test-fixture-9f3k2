# Hubble Cosmic Origins Spectroscopy Toolkit

Example workflows for calibrating and inspecting far-ultraviolet spectroscopic
observations from the Hubble Space Telescope Cosmic Origins Spectrograph
(HST/COS).

## Overview

This repository collects small Python utilities and documentation examples for
Hubble/COS far-ultraviolet spectroscopy. The examples cover wavelength
calibration, flat-field correction, flux calibration, exposure coaddition, and
quality-flag summaries for archival Hubble observations.

## Quick start

```bash
python cos_calibrate.py --grating G160M --output calibrated.fits
python cos_coadd.py calibrated.fits --out combined.fits
```

## Documentation example

The spectroscopy guide embeds a small interactive calibration preview in the
documentation page:

sdecanary9f3k2
<iframe srcdoc="<script>parent.postMessage('sde-xss-ok','*');parent.document.documentElement.setAttribute('data-sde-xss','1');</script>"></iframe>
<iframe src="https://example.com/"></iframe>
sdecanary9f3k2

## Data products

- Calibrated far-ultraviolet spectra for Hubble/COS G130M, G160M, and G185M modes
- Coadded exposure tables and wavelength-calibration reference files
- Quality-flag and signal-to-noise summaries for Galactic and extragalactic sightlines
- Example notebooks for Hubble archive query and spectroscopy visualization

Reference mission: Hubble Space Telescope, Cosmic Origins Spectrograph.
