---
tags: [topic, quant]
date: 2026-07-25
---

# Quantitative Trading

Quantitative trading is the systematic application of mathematical models, statistical methods, and computer programs to convert investment decisions into repeatable, verifiable, and scalable systems. It does not rely on predicting the future perfectly but on compounding many weak statistical edges with discipline.

## Core Principles
- **Systematic**: rules are pre‑defined; execution is not based on human real‑time judgment.
- **Data‑driven**: signals derived from statistical regularities in data.
- **Backtestable**: every idea is falsified on historical data.
- **Diversified**: holding hundreds of stocks dilutes single‑stock risk.
- **Risk‑budgeted**: volatility, drawdown, and exposures are constrained ex‑ante.

## The Fundamental Law
> **Grinold (1989)**: IR ≈ IC × √Breadth  
> *Information Ratio* = *Information Coefficient* (average skill per bet) × √(*Number of independent bets per year*).  
> In quant: weak signals (IC ~0.03–0.05) leveraged by massive breadth (thousands of assets, daily rebalancing) lead to high IR.

## Pipeline Overview
1. **Data Acquisition & Cleaning**: multi‑source, PIT align, survivorship‑bias free, adjusted prices. *Garbage in, garbage out.*
2. **Factor Engineering**: from economic logic to factor values, with outlier treatment, neutralization, standardization (see [[Factor Evaluation]]).
3. **Alpha Prediction**: cross‑sectional return forecasting using multi‑factor models or ML ([[LightGBM]], deep learning). Decompose returns into [[Alpha and Beta]].
4. **Portfolio Construction**: integrate predictions, risk model, and constraints via mean‑variance optimization (see [[Portfolio Optimization]]).
5. **Risk Management**: factor risk decomposition, [[Risk Model (Quant)|covariance estimation (shrinkage, Barra)]], drawdown monitoring.
6. **Execution**: algorithmic trading to minimize market impact.

## Quant vs. Discretionary
| Dimension | Discretionary | Quant |
|-----------|---------------|-------|
| Decision basis | Fundamental research, gut feeling | Models, statistics |
| Breadth | Deep dive on 20–50 stocks | Evaluates 5000+ stocks simultaneously |
| Execution | Manual, capacity limited | Algorithmic, low impact |
| Emotion | Major enemy (fear/greed) | Rules fixed (but models can overfit) |
| Verifiability | Performance hard to attribute | Every return can be decomposed to factors |

They are complementary, with Quantamental blending now common at institutions.

## The Agentic Shift
LLMs and agentic workflows (see [[Agentic Quant Research]]) are transforming quant research: 
- Unlock unstructured text (news, reports) as scalable signals.
- Automate routine research steps (code writing, backtesting, report generation).
- Increase iteration speed, but demand stricter validation against lookahead bias, hallucination, and overfitting.

**Remember**: *The model is only as good as the data and the discipline.*

## See Also
- [[Alpha and Beta]]
- [[Factor Evaluation]]
- [[Multifactor Stock Selection]]
- [[Portfolio Optimization]]
- [[Risk Model (Quant)]]
- [[Agentic Quant Research]]
- [[Time Series Analysis]]
