---
tags: [concept, factor-evaluation, performance]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程4_多因子Quant Lab.pdf"
---

# Alphalens

Alphalens 是 Quantopian 开发的因子绩效评估工具，用于分析因子或预测信号的预测能力和单调性。

## 背景
- Quantopian 是 Python 量化策略平台的先行者，旗下拥有 Zipline（回测）、Alphalens（因子评估）、Pyfolio（组合分析）等工具。
- Alphalens 专注于“因子是否能稳定预测收益”的问题。

## 主要分析功能
1. **分组平均收益**：按因子值将股票分成N组（如10组），观察每组平均收益，高因子组应稳定跑赢低因子组。
2. **分组累计收益**：各组累计收益曲线，判断单调性和稳定性。
3. **IC（Information Coefficient）时序分析**：因子值与下期收益的相关性，评估预测能力是否稳定。
4. **因子换手率**：因子排序变化速度，过高可能导致交易成本上升。

## 在 vnpy.alpha 中的应用
- `AlphaDataset` 内置 `show_feature_performance` 方法，可直接调用 Alphalens 生成完整的 tear sheet。
- ML 模型输出的预测信号同样可以视为因子，通过 Alphalens 验证其样本外表现。

## 参见
- [[Factors and Features]]
- [[ML Models for Quant]]
- [[vnpy alpha]]
