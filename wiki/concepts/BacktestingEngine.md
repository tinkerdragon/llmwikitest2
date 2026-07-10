---
tags: [concept]
---
# BacktestingEngine

[[VeighNa]]的事件驱动回测引擎，提供：
- `get_signal` 当前切片查询
- `cross_order` 全天封版撮合
- `get_cash` 资金实时计算

支持截面策略回测（PortfolioStrategy）和时序策略回测（CtaStrategy）。

参见 [[Event-driven Backtesting]]、[[AlphaStrategy]]、[[CTA Strategy]]。
