---
tags: [concept, time-series, smoothing, economics]
date: 2026-07-24
source_count: 1
---
# Hodrick‑Prescott (HP) Filter

A penalised least‑squares smoother that minimises Σ(y_t − θ_t)² + λ Σ(θ_t − 2θ_{t+1} + θ_{t+2})². It has a closed‑form solution and is popular in macroeconomics for trend‑cycle decomposition. Equivalent to a particular kernel smoother.

## Sources
- [[TSA_Lecture4_Smoothing]]

## Related
- [[Trend Filter]]
- [[Smoothing]]
