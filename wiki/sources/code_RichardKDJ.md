---
tags: [source, python, kdj, stock-screener, akshare, baostock]
date: 2026-07-24
source_count: 1
---
# Richard KDJ Backend

Source: `raw/school/code/richard_kdj_backend.py`  

A class that screens Chinese A‑share stocks based on KDJ indicator across multiple time‑frames (15‑min, 30‑min, 60‑min, daily). Uses `akshare` for symbol lookup and `baostock` for historical data. Returns a DataFrame indicating which stocks meet low‑J thresholds.

## Related
- [[KDJ]] (technical indicator)
- [[AkShare]]
- [[BaoStock]]
- [[richard-kdj]] (streamlit frontend)
