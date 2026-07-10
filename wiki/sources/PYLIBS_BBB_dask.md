---
tags: [source, python, parallel, backtrader, dask]
date: 2026-07-24
source_count: 1
---
# Bullish Breakaway Backtest (Dask version)

Source: `raw/school/PYLIBS/BBB_dask.py`  

Same logic as `BBB.py` but parallelised using Dask. Uses delayed tasks to process each stock’s data formatting before feeding to Cerebro.

## Related
- [[Backtrader]]
- [[Dask]]
- [[Backtesting]]
