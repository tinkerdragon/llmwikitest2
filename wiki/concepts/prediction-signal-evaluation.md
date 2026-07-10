---
title: "预测信号绩效评估"
tags: [concept, signal-evaluation, Alphalens, alpha]
source_count: 1
---

# 预测信号绩效评估

当单因子或多因子模型合成为一个预测信号后，需要使用 Alphalens 评价其选股能力。

## 关键指标
- **分组平均收益**：将股票按预测信号等分为10组，查看高分组是否稳定跑赢低分组。
- **分组累计收益**：收益单调性和稳定性。
- **IC 时序**：每个截面上因子值与未来收益的相关系数，衡量预测能力是否稳定。
- **因子换手率**：因子排名变化速度，过高可能带来高交易成本。

## 完整评价流程
1. `prepare_data` 准备数据集。
2. 使用 `show_feature_performance` 或直接调用 `alphalens.create_full_tear_sheet`。
3. 分析分组收益图、IC 图、换手图。
4. 最终策略绩效评估：年化收益、最大回撤、夏普比率、换手率等。

## 相关链接
- [[Alphalens]]
- [[多因子模型]]
- [[课程4：多因子Quant Lab]]