---
tags: [concept]
aliases: [事件驱动回测]
---
# 事件驱动回测

相比向量化回测精度更高，严格按照 T 时刻接收K线、计算指标、发送委托，T+1 时刻撮合委托的顺序，基本杜绝未来函数问题。[[VeighNa]]的[[BacktestingEngine]]实现此模式，一套代码可覆盖回测与实盘。

参见 [[Vectorized Backtesting]]、[[CtaTemplate]]。
