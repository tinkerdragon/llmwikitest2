---
tags: [source, time-series, arima, forecasting]
date: 2026-07-24
source_count: 1
---
# Lecture 6: Autoregressive Integrated Moving Average (ARIMA) Models

Source: `raw/school/UCB TSA/arima.pdf`  
Lecture by Ryan Tibshirani.

## Key Concepts
- **AR(p), MA(q), ARMA(p,q)** models; backshift operator; causality, invertibility.
- **Differencing and integration** → ARIMA(p,d,q).
- **Seasonal ARIMA (SARIMA)**: seasonal differencing, seasonal operators.
- **Estimation & order selection**: MLE, ACF/PACF diagnostics, Hyndman‑Khandakar algorithm.
- **Forecasting with ARIMA**; prediction intervals; long‑term behaviour.
- **ARIMAX**: adding exogenous predictors.
- Connection to simple exponential smoothing.

## Related
- [[ARIMA]] (concept)
- [[SARIMA]] (concept)
- [[Causality (Time Series)]] (concept)
- [[Invertibility (Time Series)]] (concept)
- [[Forecast Ensembling]] (topic)
