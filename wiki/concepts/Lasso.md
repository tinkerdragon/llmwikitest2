---
tags: [concept, regression, regularization, feature-selection]
date: 2026-07-24
source_count: 1
---
# Lasso

Uses an ℓ₁ penalty (λ Σ |β_j|) on linear regression coefficients. Produces sparse solutions by setting many coefficients exactly to zero, performing feature selection. No closed‑form; solved via coordinate descent.

## Sources
- [[TSA_Lecture4_Smoothing]]

## Related
- [[Ridge Regression]]
- [[Elastic Net]]
- [[Trend Filter]] (ℓ₁ on second differences)
