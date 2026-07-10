---
tags: [concept, time-series, regularization]
date: 2026-07-24
source_count: 1
---
# ℓ₁ Trend Filter

Replaces the ℓ₂ penalty of HP filter with ℓ₁ on second differences: Σ|θ_t − 2θ_{t+1} + θ_{t+2}|. Produces a piecewise‑linear fit with adaptively chosen knots. More locally adaptive than HP filter.

## Sources
- [[TSA_Lecture4_Smoothing]]

## Related
- [[Lasso]]
- [[HP Filter]]
- [[Smoothing]]
