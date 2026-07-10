---
tags: [concept, quant, factor-model]
date: 2026-07-25
---

# Alpha and Beta

In quantitative finance, the return of an asset or portfolio is decomposed into systematic exposures (Beta) and idiosyncratic skill (Alpha).

## Definitions
- **Beta (β)**: The part of return explained by exposure to common risk factors (market, style, industry). It is a *compensation for bearing systematic risk*, and can be cheaply replicated via index funds/ETFs.
- **Alpha (α)**: The residual return after accounting for all systematic exposures. It represents the *manager's genuine skill* or predictive edge, but is scarce, expensive, and decays as it becomes crowded.

## Formal Decomposition
Under a multi‑factor model (see [[Multifactor Stock Selection]]):
```
R_i = α_i + Σ_k β_i,k * F_k + ε_i
```
where F_k are factor returns, β_i,k are exposures, and ε_i is idiosyncratic (specific) risk.

## Active Management Law
**Grinold's Fundamental Law:**  
IR ≈ IC × √Breadth  

- **IR** (Information Ratio): measures excess return per unit of active risk.
- **IC** (Information Coefficient): correlation between forecasts and actual outcomes (see [[Factor Evaluation]]).
- **Breadth**: number of independent bets per year.

A quant strategy with moderate IC (0.03) but huge breadth (e.g., 1000 stocks daily) can achieve high IR.

## Dynamic Nature
- **Alpha decay**: what is alpha today becomes beta tomorrow as it is discovered and crowded. Classic style factors (value, size) were once alpha, now are risk factors.
- **Portable Alpha**: isolating alpha by hedging out beta; e.g., market‑neutral strategies.

## Relevance in Agent Era
[[Agentic Quant Research]] accelerates alpha discovery, but also accelerates decay. New alpha tends to come from less crowded, novel data sources (alternative data, text analytics via LLMs).

## See Also
- [[Multifactor Stock Selection]]
- [[Factor Evaluation]]
- [[Portfolio Optimization]]
- [[Risk Model (Quant)]]
