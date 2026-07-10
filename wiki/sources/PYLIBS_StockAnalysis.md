---
tags: [source, python-class, quantitative-analysis, technical-indicators, candlestick-patterns]
date: 2026-07-24
source_count: 1
---
# StockAnalysis Class

Source: `raw/school/PYLIBS/StockAnalysis.py`  

A feature‑rich class built on [[StockData]] that adds technical indicators (EMA, SMA, RSI, MACD, Supertrend), candlestick pattern recognition (engulfing, doji, hammer, inverted hammer), and interactive Dash‑based candlestick and MACD charts.

## Key Features
- `fetch_data()`: fetch from Tushare or Yahoo Finance, then adds whisker/length/color columns.
- `add_ema_col()`, `add_sma_col()`, `add_rsi_col()`: compute indicators.
- `macd()`: calculates MACD line, signal, crossover strength, and relationship to EMA 200.
- `display_main_graph()`, `display_macd_graph()`: launch Dash apps with interactive zoom.
- `_detect_trend()`: uses three Supertrend indicators to derive a consensus trend signal.

## Related
- [[Plotly]] (used for figures)
- [[Dash]] (used for interactive apps)
- [[MACD]] (technical indicator)
- [[RSI]] (technical indicator)
- [[Supertrend]] (technical indicator)
