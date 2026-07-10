---
tags: [concept, quant, agent, llm]
date: 2026-07-25
---

# Agentic Quant Research

The integration of LLMs and autonomous agents is reshaping quantitative research, turning text into scalable signals and automating the research loop.

## Layer 1: LLM as Alternative Data Engine
Traditional lexicon‑based sentiment fails at nuance. LLMs can:
- Score earnings call transcripts for management tone, hedging, confidence.
- Extract supply‑chain relationships from text.
- Generate news sentiment signals (Lopez‑Lira & Tang 2023).

These signals become new alpha factors when evaluated via standard [[Factor Evaluation]] rules.

## Layer 2: Agentic Research Workflow
An autonomous loop of:
1. **Hypothesis generation**: read literature, propose factor logic.
2. **Code implementation**: write Polars/backtest code, unit tests.
3. **Backtest/Evaluation**: run IC, quantile analysis, produce report.
4. **Self‑critique**: detect lookahead bias, overfitting, suggest improvements.
5. **Human gatekeeping**: economic rationale review, decision to add to factor library.

Tools: Claude Code, [[Hermes Agent]], Microsoft [[Qlib]], RD‑Agent. [[AI Harness]] and agentic frameworks provide the infrastructure.

## Layer 3: Pitfalls & Discipline
- **Training lookahead**: LLM training data may contain future information; always validate on knowledge‑cutoff‑free out‑sample.
- **Hallucination & instability**: LLM outputs stochastic; use structured output, multiple samples, median aggregation.
- **Massive overfitting**: agents can test hundreds of factors overnight; tighten significance thresholds (t > 4), pre‑register, preserve hold‑out test sets.
- **Crowding & homogeneity**: similar base models produce correlated signals, raising systemic risk (cf. Quant Quake 2007). Proprietary data and unique models are the moat.

**Key takeaway**: Agents reduce the marginal cost of research to near zero, so discipline (verification, auditing, risk control) becomes the survival condition.

## See Also
- [[AI Harness]]
- [[Hermes Agent]]
- [[Alpha and Beta]]
- [[Factor Evaluation]]
