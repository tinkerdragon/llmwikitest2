---
tags: [source, python-class, technical-analysis, zigzag, pivot-points]
date: 2026-07-24
source_count: 1
---
# ZigZag Class

Source: `raw/school/PYLIBS/zigzag.py`  

Implements a ZigZag pivot‑finding algorithm on price series. Identifies peaks and valleys based on a user‑defined percentage threshold, then fits linear regression lines to triples of consecutive pivots (support/resistance lines) and plots them on a candlestick chart.

## Key Features
- `zigzag()`: returns pivot array (1 = peak, -1 = valley).
- `detect_snr()`: fits regression lines on pivots with an adjusted R² threshold to draw support/resistance.
- `plot()`: creates an interactive Plotly figure with candlesticks, pivots, and support/resistance lines.

## Related
- [[Plotly]]
- [[Linear Regression]] (used for trendlines)
