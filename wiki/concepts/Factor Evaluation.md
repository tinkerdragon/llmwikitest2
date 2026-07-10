---
tags: [concept, quant, factor]
date: 2026-07-25
---

# Factor Evaluation

Factor evaluation measures how well a factor predicts future cross‑sectional returns, its stability, and its implementability.

## 1. Predictive Ability

### IC (Information Coefficient)
- **RankIC** is the rank correlation between factor values at time t and forward returns at t+1.
- **ICIR** = mean(IC) / std(IC) — the signal‑to‑noise ratio, reflecting stability.

Typical A‑share daily thresholds:
| Metric | Usable | Good |
|--------|--------|------|
| |IC| mean | > 0.03 | > 0.05 |
| |ICIR| | > 0.5 | > 1.0 |

### Significance & Multiple Testing
- t‑statistic = ICIR × √n > 2 is baseline, but after testing thousands of factors, threshold should rise to 3–4 (Harvey, Liu & Zhu 2016).
- Cumulative IC curve slope is more important than mean: flattening indicates decay/crowding.

### Quantile Analysis (Layered Backtest)
- Sort stocks into deciles by factor, rebalance, and compute average forward return per decile.
- Ideal: monotonic increase from low to high decile.
- Red flags: U‑shape (non‑linearity), only extreme decile works, asymmetry (all alpha from short side, hard in A‑shares).

## 2. Tradability

- **Turnover**: high turnover → transaction costs eat returns. Signal half‑life should be considered.
- **Capacity**: if factor is concentrated in small‑caps, size scalability limited.
- **Cost model**: must incorporate trading costs, market impact, and short‑selling constraints (especially in A‑share market).

## 3. Incremental Value

- Correlation with existing factor library: a new factor is valuable only if it provides orthogonal information.
- **Marginal contribution**: after regressing on existing factors (or Barra styles), the residual IC should still be significant; otherwise, it's redundant.

## Example Workflow (Polars)
Cross‑sectional IC computation:
```python
ic = (df.group_by("date")
      .agg(pl.corr(pl.col("factor").rank(), pl.col("fwd_ret").rank()).alias("ic")))
```

## Tools & References
- `[[LightGBM]]` and `SHAP` for non‑linear evaluation.
- `[[Polars]]` for efficient computation.
- Harvey, Liu & Zhu (2016) for multiple testing adjustments.

## See Also
- [[Alpha and Beta]]
- [[Multifactor Stock Selection]]
- [[Portfolio Optimization]]
