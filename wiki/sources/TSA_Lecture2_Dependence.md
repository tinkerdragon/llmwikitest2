---
tags: [source, time-series, dependence, stationarity]
date: 2026-07-24
source_count: 1
---
# Lecture 2: Measures of Dependence and Stationarity

Source: `raw/school/UCB TSA/dependence.pdf`  
Lecture by Ryan Tibshirani.

## Key Concepts
- **Auto‑covariance and cross‑covariance functions**: measure linear dependence within and between series.
- **Stationarity**: weak (constant mean, auto‑covariance depends only on lag) vs. strong.
- **Gaussian processes**: weak stationarity implies strong stationarity.
- **Trend stationarity**: series stationary around a deterministic trend.
- **Sample auto‑covariance and auto‑correlation**: empirical estimation using `acf()` in R.
- Covariance estimation for random walk, moving average, and cross‑correlation (e.g., Covid‑19 cases → deaths).

## Related
- [[Stationarity]] (concept)
- [[Auto‑covariance]] (concept)
- [[Gaussian Process]] (concept)
- [[Cross‑correlation]] (concept)
