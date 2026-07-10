---
title: "Alphalens"
tags: [tool, factor-analysis, Quantopian]
source_count: 1
---

# Alphalens

Quantopian 开源的因子绩效分析库，与 Zipline 和 Pyfolio 配套。

## 主要功能
- 分组收益分析：按因子值分组，计算各组的平均收益和累计收益。
- IC 分析：时间序列 IC、均值 IC。
- 换手率：因子排序的稳定性。
- 提供 `create_full_tear_sheet` 生成完整报告。

## 在 vnpy.alpha 中的应用
- 因子特征绩效分析：`show_feature_performance` 调用 Alphalens。
- ML 预测信号也用 Alphalens 评估。

## 背景
- Quantopian 已关闭，但 Alphalens 作为独立库仍被维护。

## 相关链接
- [[预测信号绩效评估]]
- [[课程4：多因子Quant Lab]]