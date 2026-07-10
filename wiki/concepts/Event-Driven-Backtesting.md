---
tags: [concept, backtesting, event-driven]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程3_CTA量化投研.pdf"
---

# 事件驱动回测

事件驱动回测（Event-Driven Backtesting）是按时间顺序模拟真实交易流程的回测方法，精度高，能有效避免未来函数。

## 与向量化回测的对比
- **向量化回测**：一次性对整个矩阵运算，速度极快，但容易引入未来信息（如全样本标准化），精度低。
- **事件驱动回测**：逐条K线推进，每个时间点只能看到当时的历史数据，模拟实盘顺序。

## 运行原理
- **T 时刻**：收到完整 K 线 → 计算指标/信号 → 发送交易委托。
- **T+1 时刻**：委托撮合检查（以次日开盘价或 VWAP 成交） → 更新持仓和资金。
- 严格保持事件顺序，杜绝未来函数。

## 在 VeighNa 中的实现
- `BacktestingEngine` 负责回测，`StrategyEngine` 负责实盘，二者共享同一套策略模板（`CtaTemplate`）。
- 策略代码无需修改即可从回测切换到实盘（见[[CTA Strategy Development]]）。
- 支持截面类策略的 `AlphaStrategy` 回测引擎，处理信号切片、资金计算、全天封版等细节（见[[vnpy alpha]]）。

## 优缺点
- **优点**：高保真度，可直接过渡到实盘。
- **缺点**：速度较慢，对数据质量要求高。

## 参见
- [[CTA Strategy Development]]
- [[VeighNa Platform]]
