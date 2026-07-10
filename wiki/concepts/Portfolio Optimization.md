---
tags: [concept, quant, portfolio]
date: 2026-07-25
---

# Portfolio Optimization

Portfolio optimization aims to find the weights that maximize expected return for a given risk level, or equivalently maximize Sharpe ratio subject to constraints.

## Mean‑Variance Optimization (Markowitz 1952)
Maximize w'μ − (λ/2) w' Σ w subject to sum(w) = 1, w ≥ 0, and additional constraints.

**Inputs:**
- **μ** (expected returns): from [[Alpha and Beta]] predictions (factor models, ML).
- **Σ** (covariance matrix): from [[Risk Model (Quant)]] (factor model + shrinkage).
- **λ** (risk aversion): determined by product mandate (e.g., index enhancement vs market neutral).

## The Efficient Frontier
- Set of portfolios that offer the highest return for a given risk.
- **Global Minimum Variance (GMV)** portfolio sits at the left‑most point; requires only Σ, no μ — most robust.
- **Tangency portfolio (Maximum Sharpe)** touches the capital market line when combined with risk‑free asset.
- Two‑fund separation: all investors hold a mix of the tangency portfolio and the risk‑free asset.

## Constraints Are the Key
Unconstrained MVO yields extreme weights; real‑world constraints add robustness:
- Position caps (e.g., 1.5% per stock)
- Sector/industry neutrality (|B' w| ≤ bound)
- Style factor neutrality (e.g., Barra factors)
- Turnover limit: penalty on |w - w_prev| to avoid excessive trading
- Transaction cost: explicit term in objective function

## Covariance Estimation Shrinkage
Sample covariance is noisy when N ~ T. Shrinkage estimators pull the sample covariance toward a more structured (low‑parameter) target, reducing out‑of‑sample error. Classic approach: Ledoit‑Wolf (2004), often applied before optimization. See [[Risk Model (Quant)]].

## Practical Implementation
Using `[[cvxpy]]` (modeling language) and `[[MOSEK]]` or `OSQP` solvers:
```python
import cvxpy as cp
w = cp.Variable(n)
prob = cp.Problem(cp.Maximize(mu@w - lam/2*cp.quad_form(w, Sigma) - tc*cp.norm1(w-w_prev)),
                  [cp.sum(w) == 1, w >= 0, w <= 0.015, 
                   cp.abs(B.T @ w) <= 0.10,
                   cp.norm1(w-w_prev) <= 0.30])
prob.solve(solver=cp.MOSEK)
```

Robust enhancements: Black‑Litterman for μ blending, Michaud resampling, and L2 regularization on weights.

## Performance Metrics
After optimization, evaluate:
- [[Sharpe ratio]]
- [[Maximum drawdown]], Calmar ratio
- [[Information ratio]] (vs benchmark)
- Factor attribution (verify returns align with intended exposures).

## See Also
- [[Alpha and Beta]]
- [[Factor Evaluation]]
- [[Risk Model (Quant)]]
- [[Agentic Quant Research]]
