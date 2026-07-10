---
tags: [concept, CTA, strategy, backtesting]
date: 2026-07-24
---
# CTA Strategy

商品交易顾问策略，典型时序策略。核心概念：
- [[Event-driven Backtesting]]：事件驱动回测，逐K线处理，消除未来函数。
- VeighNa模板：[[CtaTemplate]]定义参数/变量，回调函数(on_init, on_bar)与主动函数(send_order)。
- 辅助类：[[BarGenerator]]合成K线，[[ArrayManager]]缓存计算指标。
- 信号类型：趋势跟踪（均线、MACD）、趋势突破（通道、形态）、过滤增强（ATR, DMI）。
- 出场逻辑：反向信号、固定止盈止损、移动止损（跟踪ATR）。
- 动态仓位：基于ATR固定风险度反比例调整。
- 回测评估：年化收益、最大回撤、夏普比率、收益回撤比，四张绩效图表。
- 参数优化：避免过拟合，选择平稳参数。
- 模拟与实盘：[[SimNow]]，盘中异常处置流程。

关联页面：[[sources/course3_cta_quant_research|课程3]] [[BarGenerator]] [[ArrayManager]]