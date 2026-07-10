---
tags: [source, time-series, forecasting, ensemble, calibration]
date: 2026-07-24
source_count: 1
---
# Lecture 8: Advanced Topics: Forecasting, Ensembling, and Calibration

Source: `raw/school/UCB TSA/advanced.pdf`  
Lecture by Ryan Tibshirani.

## Key Concepts
- **Theta model**: simple decomposition‑based method, closely related to exponential smoothing.
- **Prophet model**: additive model with flexible trend, Fourier seasonality, holiday effects, and ℓ₁ trend filtering.
- **Neural network autoregression (NNAR)**, **DeepAR** (LSTM‑based probabilistic forecasting).
- **Ensembling**:
  - Untrained (average, median) – robust, often very competitive (e.g., COVID‑19 hub).
  - Trained (linear stacking, mirror descent) – can compete with best individual models.
- **Calibration**:
  - **Quantile tracking** (online update of prediction intervals to achieve long‑run coverage).
  - **PIT calibration**: uniformity of probability integral transform; diagnostic for over/under‑dispersion.

## Related
- [[Theta Model]] (concept)
- [[Prophet Model]] (concept)
- [[DeepAR]] (concept)
- [[Forecast Ensembling]] (concept)
- [[Calibration (Forecasting)]] (concept)
- [[Quantile Tracking]] (concept)
