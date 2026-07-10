---
title: "CTA 策略"
tags: [concept, strategy, commodity-trading-advisor, futures]
source_count: 2
---

# CTA 策略（商品交易顾问策略）

量化交易中的一种时序类策略，通常用于期货市场。

## 核心特征
- 单一合约操作，可能存在空仓。
- 除了换月移仓外，交易的合约不变。
- 基于技术指标或价格形态产生买卖信号。

## 策略开发（基于 VeighNa）
使用 `CtaTemplate` 模板：
- **回调函数**：`on_init` 初始化，`on_start` 启动，`on_bar` 收到 K 线推送。
- **主动函数**：`send_order` 下单，`cancel_order` 撤单。
- 辅助类 `BarGenerator`（K线合成）、`ArrayManager`（数据缓存和指标计算）。

## 信号类型
- **趋势跟踪**：均线金叉死叉（SMA、EMA 等）、震荡指标（RSI、MACD）。
- **趋势突破**：通道突破（Donchian、Keltner、Boll）、形态突破（三角形态、日内高低点）。
- **信号过滤**：ATR 波动范围、DMI 方向、CCI 位置、RSI 阈值。

## 出场逻辑
- 反向信号平仓
- 固定止盈止损（易过度拟合）
- 移动止损（傻瓜式跟踪趋势）

## 仓位管理
- 基于 ATR 的动态仓位：固定风险度 / ATR → 反比例调整，平滑资金曲线。

## 相关链接
- [[双均线策略]]
- [[事件驱动回测]]
- [[BarGenerator]]
- [[ArrayManager]]
- [[课程3：CTA 时序策略投研]]