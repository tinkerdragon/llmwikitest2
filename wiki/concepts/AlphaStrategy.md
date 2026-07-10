---
tags: [concept]
---
# AlphaStrategy

[[vnpy.alpha]] 截面策略模板，继承自 PortfolioStrategy。回调 `on_init`, `on_bars`, `on_trade`；主动函数 `get_signal`, `get_cash`, `set_target`, `execute_trading`。实现动态调仓：获取信号、排序、生成买卖清单并执行。

与[[BacktestingEngine]]配合完成回测。

参见 [[Alpha]]、[[AlphaDataset]]、[[Trade Execution]]。
