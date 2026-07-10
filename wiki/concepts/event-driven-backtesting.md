---
title: "事件驱动回测"
tags: [concept, backtesting, event-driven]
source_count: 2
---

# 事件驱动回测

事件驱动 (Event-driven) 回测模式，是 VeighNa 等专业平台采用的高精度回测方法。

## 原理
- T 时刻：收到完整 K 线，计算指标和信号，发送交易委托。
- T+1 时刻：委托撮合检查，严格事件顺序，收到委托回报。
- 基本杜绝未来函数问题。

## 与向量化回测的对比
| 特性 | 向量化回测 | 事件驱动回测 |
|------|------------|--------------|
| 速度 | 快 | 慢 |
| 精度 | 低 | 高 |
| 未来函数 | 容易引入 | 基本避免 |

## 在 VeighNa 中的应用
- `BacktestingEngine` 提供事件驱动回测环境。
- CTA 策略通过 `CtaTemplate` 模板，配合 `BarGenerator` 和 `ArrayManager` 实现回调。
- 截面策略（`AlphaStrategy`）也依赖相同引擎，处理信号切片和委托。

## 相关链接
- [[CTA 策略]]
- [[课程3：CTA 时序策略投研]]
- [[课程4：多因子Quant Lab]]
- [[VeighNa Trader]]