---
tags: [concept, time-series, stationarity]
date: 2026-07-24
source_count: 1
---
# Stationarity

A time series is **weakly stationary** if its mean and variance are constant over time and the auto‑covariance depends only on the lag. Strong stationarity requires that the joint distribution of any collection of points is invariant under shifts. For Gaussian processes, weak and strong stationarity coincide.

## Relevance in Quant Finance
Many asset returns are assumed stationary after differencing; this property justifies using ARIMA models. Non‑stationary data (e.g., prices) often need transformation.

## Related Lectures
- [[TSA_Lecture2_Dependence]]
- [[ARIMA]]

## Related Wiki Pages
- [[Auto‑covariance]]
- [[Gaussian Process]]
- [[Time Series Analysis]]
