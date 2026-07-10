---
title: "双均线策略"
tags: [concept, strategy, moving-average, CTA]
source_count: 2
---

# 双均线策略

经典的 CTA 时序策略：采用两根不同周期的移动平均线，通过金叉做多、死叉做空。

## 实现要点（VeighNa 平台）
- 使用 `CtaTemplate`，继承并实现 `on_bar` 回调。
- 利用 `ArrayManager` 快速计算 SMA 或 EMA。
- 允许双向交易，固定手数（例如 1 手）。
- 常见参数：快线 20 周期，慢线 120 周期。

## 变体与优化
- 均线类型：SMA、EMA、WMA、KAMA、DEMA、HMA、VWMA 等。
- 增加信号过滤（如 ATR、DMI），避免频繁假突破。
- 移动止损保护浮盈。
- 动态仓位基于 ATR。

## 相关链接
- [[CTA 策略]]
- [[课程2：AI Agent 驱动的量化学习流程]]
- [[课程3：CTA 时序策略投研]]
- [[移动止损]]