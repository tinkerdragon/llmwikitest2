---
tags: [entity, python, data]
date: 2026-07-25
---

# Polars

A high‑performance DataFrame library for Python, built on Apache Arrow. Key features:
- **Columnar, lazy evaluation**: enables faster and memory‑efficient operations than pandas.
- **Multithreaded**: automatically parallelizes across CPU cores.
- **Rich window/group functionality**: ideal for quantitative factor computations (e.g., cross‑sectional ranking, rolling regressions).

In quant research, Polars is rapidly replacing pandas for ETL and factor calculation pipelines, especially for large datasets (5000 stocks × 10 years × daily = ~12M rows). Example: [[Factor Evaluation]] momentum factor implementation.

## See Also
- [[LightGBM]], [[cvxpy]]
