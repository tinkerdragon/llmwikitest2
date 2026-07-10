---
tags: [concept, signals, exits, CTA]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程3_CTA量化投研.pdf"
---

# 趋势信号与出场逻辑

CTA策略主要依赖趋势信号判断进场方向，并通过出场逻辑控制风险与获利。

## 趋势跟踪类信号
- **均线系统**：SMA, EMA, WMA, KAMA, DEMA, HMA, VWMA 等。金叉做多，死叉做空。
- **震荡指标**：RSI 超买超卖、MACD 柱放大，胜率略高但盈亏比略低。

## 趋势突破类信号
- **通道突破**：Donchian Channel, Keltner Channel, Bollinger Bands。
- **形态突破**：三角形态、日内高低点突破。
- 胜率略低但盈亏比高。

## 信号过滤增强
- **趋势强度**：ADX, ATR, 标准差（波动率）。
- **趋势方向**：DMI 过滤，CCI 位置，RSI 阈值。
- 用于减少假突破，提高信号质量。

## 出场逻辑
- **反向信号**：出现与持仓方向相反的开仓信号时平仓。
- **固定止盈/止损**：基于开仓价、固定百分比或 ATR 倍数。风险较高，容易过拟合。
- **移动止损**（Chandelier Exit）：跟踪高点回撤一定幅度即离场，不猜测趋势终点，是常用的保护性出场方式。

## 动态仓位控制
- 基于市场风险（如 ATR）反向调整仓位大小：固定风险度 / ATR。
- 在信号不变的情况下可提升夏普比率，平滑资金曲线。

## 参见
- [[CTA Strategy Development]]
- [[Event-Driven Backtesting]]
