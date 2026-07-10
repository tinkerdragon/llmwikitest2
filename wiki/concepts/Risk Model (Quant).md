---
tags: [concept, quant, risk]
date: 2026-07-25
---

# Risk Model (Quant)

A risk model decomposes portfolio variance into systematic and specific components, enabling risk control and attribution.

## Factor‑Based Models (Barra Paradigm)
Portfolio variance σ²_p = w' Σ w, where Σ is approximated by:
```
Σ = B F B' + Δ
```
- **B**: N×K matrix of factor exposures (e.g., industry dummies, style factors).
- **F**: K×K factor covariance matrix (stable to estimate since K ≈ 30–40).
- **Δ**: diagonal matrix of specific (idiosyncratic) variances.

This reduces the impossible task of estimating N(N+1)/2 parameters (for 5000 stocks, ~12.5M) to K² + N (a few thousand).

## Covariance Estimation
1. **Sample covariance**: unbiased but noisy; requires T ≫ N to be invertible.
2. **EWMA (Exponentially Weighted Moving Average)**: Σ_t = λ Σ_{t-1} + (1-λ) r_t r_t', with λ≈0.94 (RiskMetrics). Handles volatility clustering but reduces effective sample size.
3. **Shrinkage (Ledoit‑Wolf)**: blends sample covariance with a low‑parameter target (constant correlation, single‑index model, or scaled identity). Trade‑offs: a small bias to eliminate large estimation variance. δ is chosen analytically to minimize expected Frobenius error.

## Risk Factor vs Alpha Factor
| Role | Risk Factor | Alpha Factor |
|------|-------------|--------------|
| Purpose | Explain common movements | Predict cross‑sectional returns |
| Requirement | Stable exposures, high explanatory power | Significant IC, low correlation with others |
| Evolution | Long‑lived, structural | Discovered → crowding → becomes risk factor |

Example: size and value were once alpha sources; now they are part of standard risk models.

## In Practice
- Risk models are used to set constraints in portfolio optimization (see [[Portfolio Optimization]]), to hedge out unwanted bets, and for performance attribution.
- Shrinkage methods improve out‑of‑sample Sharpe ratios by reducing extreme weight allocations.

## See Also
- [[Portfolio Optimization]]
- [[Factor Evaluation]]
- [[Alpha and Beta]]
