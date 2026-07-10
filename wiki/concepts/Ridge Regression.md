---
tags: [concept, regression, regularization]
date: 2026-07-24
source_count: 1
---
# Ridge Regression

Adds an ℓ₂ penalty (λ Σ β_j²) to the least‑squares loss. Shrinks coefficients toward zero but does not produce exact zeros. The closed‑form solution is (XᵀX + λI)^{-1}Xᵀy. Works well when features are correlated or p approaches n.

## Sources
- [[TSA_Lecture4_Smoothing]]

## Related
- [[Lasso]]
- [[Regularization]]
