---
tags: [source, quant, course, agent-era]
date: 2026-07-25
source: raw/量化交易101_v2_4.pdf
---

# Quantitative Trading 101: From Data to Portfolio (2026 v2.4)

Presented by S.L., this 44‑slide intensive covers the full quant pipeline from data to portfolio optimization, and the emerging Agentic paradigm.

## Outline
1. **Basics**: definition of quant trading (weak signal × breadth × risk control), contrast with discretionary trading; two case studies: pair trading (stat arb) and A‑share short‑term reversal.
2. **Data**: level1/level2/market microstructure; alternative data (text, satellite, supply chain); PIT principle and survivorship bias. Tech stack: Polars for ETL, Parquet, LightGBM, MOSEK/cvxpy.
3. **Multi‑Factor Model**: return decomposition (R = α + ΣβF + ε), four assumptions (linearity, factor uncorrelation, residual independence, observable exposure); uses: return prediction, risk decomposition, portfolio construction.
4. **Factor Engineering**: momentum example with Polars; MAD outlier trimming, industry neutralization, z‑score. Distribution diagnostics. Factor evaluation via IC, ICIR, quantile analysis. Combination methods: scoring, LightGBM, GRU, ensemble.
5. **Agent Era**: LLM as alternative data engine (sentiment scoring, management tone); agentic research workflow (hypothesis → implement → backtest → critique); pitfalls: training lookahead, hallucination, crowding, overfitting.
6. **Portfolio Optimization**: risk models (Barra framework, covariance shrinkage — Ledoit‑Wolf), mean‑variance optimization, efficient frontier, capital market line, constraints (position limits, sector/style neutrality, turnover), transaction costs; tools: cvxpy, MOSEK.
7. **Performance Evaluation**: Sharpe, information ratio, max drawdown / Calmar, Sortino, win rate, attribution (Brinson / factor).
8. **Key Takeaways**: Grinold's law (IR ≈ IC × √Breadth), importance of data quality and discipline, Agent doesn't replace statistical rigor.

## Related Pages
- [[Quantitative Trading]] — comprehensive overview
- [[Alpha and Beta]] — α/β decomposition
- [[Factor Evaluation]] — IC, ICIR, monotonicity
- [[Portfolio Optimization]] — MVO, efficient frontier
- [[Risk Model (Quant)]] — covariance, shrinkage
- [[Agentic Quant Research]] — LLM in quant workflows
- Entities: [[Polars]], [[LightGBM]], [[cvxpy]], [[MOSEK]]
