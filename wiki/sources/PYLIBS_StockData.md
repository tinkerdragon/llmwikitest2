---
tags: [source, python-library, data-fetching, tushare, yfinance]
date: 2026-07-24
source_count: 1
---
# StockData Class (DATA.py)

Source: `raw/school/PYLIBS/DATA.py`  

A Python class to fetch stock data from Tushare or Yahoo Finance, store multiple stocks in a bundle, and preprocess OHLC data (upper/lower whiskers, body length, color).

## Key Features
- `fetch_data(source, stock_symbol, start_date, end_date, interval, simple)`: loads data; if `stock_symbol` is a list, stores in a bundle.
- Preprocessing adds columns: `Upperwhisker`, `Lowerwhisker`, `Color`, `Length`.
- `return_data()` returns the stored DataFrame or bundle.

## Related Entities
- [[Tushare]]
- [[YFinance]]
- [[StockAnalysis]] (uses this class)
