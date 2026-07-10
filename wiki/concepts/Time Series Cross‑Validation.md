---
tags: [concept, time-series, model-evaluation]
date: 2026-07-24
source_count: 1
---
# Time Series Cross‑Validation

A model evaluation method where we sequentially extend the training set, refit the model, and make h‑step ahead forecasts. It provides an honest estimate of out‑of‑sample prediction error, unlike simple train‑test splits that don’t account for refitting. Often used to select tuning parameters (lags, window sizes, ARIMA orders).

## Sources
- [[TSA_Lecture3_Regression]]
- [[TSA_Lecture6_ARIMA]]
- [[TSA_Lecture7_ETS]]

## Related
- [[Backtesting]]
- [[Forecasting]]
- [[Quantitative Trading]]
