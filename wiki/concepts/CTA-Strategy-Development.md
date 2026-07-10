---
tags: [concept, CTA, strategy, VeighNa]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程3_CTA量化投研.pdf"
---

# CTA 策略开发

CTA（商品交易顾问）策略是时序类量化策略，在单一合约上产生多空信号，常使用趋势跟踪或突破逻辑。

## VeighNa CTA 策略模板
- 基类 `CtaTemplate` 提供标准接口。
- **参数与变量**：策略参数由外部配置，变量由内部计算，均需在对应列表中定义。
- **回调函数**：
  - `on_init()`：初始化，创建 BarGenerator、ArrayManager，加载历史数据。
  - `on_start()`：策略进入可交易状态。
  - `on_bar(bar)`：主逻辑，收到K线推送后更新缓存、计算指标、判断信号、执行委托。
  - `on_stop()`：停止交易收尾。
- **主动函数**：`send_order`, `cancel_order`, `cancel_all`。

## 核心辅助类
- **[[BarGenerator]]**：合成任意周期K线（tick→1分钟→N分钟/小时）。
- **[[ArrayManager]]**：缓存固定长度K线数组，快速计算SMA、EMA、RSI等常用指标。

## 典型开发流程
1. 编写策略代码，继承 `CtaTemplate`。
2. 实现 `on_bar` 中的信号逻辑：全撤之前委托 → 更新ArrayManager → 计算指标 → 判断多空 → 发单。
3. 运行回测，评估绩效（年化收益、最大回撤、夏普比率、资金曲线等）。
4. 参数优化（使用优化器，避免过拟合）。
5. 通过[[SimNow]]仿真验证，再切换实盘。

## 策略变体
- 不同均线类型（SMA, EMA, KAMA等）。
- 趋势跟踪信号与突破信号（见[[Trend Signals and Exits]]）。
- 动态仓位控制（ATR反比例）。
- 多种出场逻辑：反向信号、固定/移动止损。

## 常见痛点与 Agent 解决
- 代码重复、品种/参数手动修改易错等问题，可通过 Harness + Agent 自动化。
- 使用[[Claude Code]]或[[Kilo Code]]消化策略代码，按需求修改和回测。

## 参见
- [[Event-Driven Backtesting]]
- [[Trend Signals and Exits]]
- [[VeighNa Platform]]
