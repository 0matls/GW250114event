# GW250114 — Parameter Estimation via Matched Filtering

## Overview

On January 14, 2025 at 08:22:03 UTC, LIGO detected a gravitational-wave signal (GW250114) consistent with a binary black hole (BBH) merger. This notebook performs an independent parameter estimation of that event using matched filtering techniques applied to publicly available strain data from the LIGO Livingston (L1) detector.

The analysis estimates four key source parameters (the two component masses, the coalescence phase, and the arrival time offset) by maximizing the signal-to-noise ratio (SNR) between the observed strain and a family of theoretical waveform templates generated with the **IMRPhenomD** approximant. Results are compared against the published values from the GW250114 discovery paper.

---

## Notebook Structure

1. **Data Preprocessing** — strain data is fetched from the LIGO Open Science Center, Tukey-windowed to suppress edge effects, and band-passed between 20–1000 Hz.
2. **Frequency-Domain Conversion & Antenna Patterns** — the filtered strain is Fourier-transformed and the L1 antenna pattern functions F₊, F× are computed at the event's sky location.
3. **Noise PSD Estimation** — a pre-event background segment is used to estimate the detector PSD via Welch's method, without windowing, to avoid biasing the noise statistics.
4. **Matched Filtering** — frequency-domain templates are generated with the IMRPhenomD approximant and the matched-filter SNR is evaluated as a noise-weighted inner product between the data and the template.
5. **Grid Search** — a parallelised hierarchical grid search first constrains the arrival time Δt and coalescence phase, then the component masses, using SNR contour maps to progressively narrow the parameter space.
6. **Differential Evolution** — a global optimisation over all four parameters (m₁, m₂, phase, Δt) is run with SciPy's `differential_evolution`, using an aggressive mutation strategy to escape local minima. Detector-frame masses are then converted to source-frame quantities using the event redshift.
7. **Waveform Reconstruction** — the best-fit template is generated in the time domain, whitened, and overlaid on the observed strain to visually assess the quality of the recovery.

---

## Dependencies

- [`gwpy`](https://gwpy.github.io/) — strain data fetching and time-series handling
- [`pycbc`](https://pycbc.org/) — waveform generation, matched filtering, detector geometry
- [`lal`](https://lscsoft.docs.ligo.org/lalsuite/) — LIGO Algorithm Library (backend)
- `numpy`, `scipy`, `matplotlib` — numerics and visualisation

---

