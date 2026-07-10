---
tags: [concept, calibration, online-learning]
date: 2026-07-24
source_count: 1
---
# Quantile Tracking

An online algorithm by Angelopoulos, Candès, and Tibshirani (2023) that updates a predicted quantile ˆq_{1−α} to ensure long‑run coverage of prediction intervals. Update: if miss → increase ˆq by η(1−α); if cover → decrease ˆq by ηα. No distributional assumptions.

## Sources
- [[TSA_Lecture8_Advanced]]

## Related
- [[Calibration (Forecasting)]]
- [[Conformal Prediction]]
