---
tags: [source, time-series, regularization, smoothing]
date: 2026-07-24
source_count: 1
---
# Lecture 4: Regularization and Smoothing

Source: `raw/school/UCB TSA/smoothing.pdf`  
Lecture by Ryan Tibshirani.

## Key Concepts
- **High‑dimensional regression troubles** (p > n).
- **Ridge (ℓ₂) and Lasso (ℓ₁) regularization**; bias‑variance trade‑off.
- **Smoothing methods**:
  - Linear filters (moving average, kernel smoothing).
  - Hodrick‑Prescott (HP) filter: penalized ℓ₂ on second differences.
  - ℓ₁ trend filter: sparse second differences → piecewise linear estimates.
- **Additive models**: replacing linear terms with smooth transformations.

## Related
- [[Ridge Regression]] (concept)
- [[Lasso]] (concept)
- [[Smoothing]] (concept)
- [[HP Filter]] (concept)
- [[Trend Filter]] (concept)
- [[Additive Models]] (concept)
