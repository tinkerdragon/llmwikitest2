---
tags: [concept, machine-learning, quant]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程4_多因子Quant Lab.pdf"
---

# 量化中的机器学习模型

机器学习模型在多因子选股中用于将大量因子特征合成为预测信号，捕捉非线性关系和交互作用。

## 监督学习框架
- 特征 x：因子数据
- 标签 y：未来收益（如 `ref(close,-3)/ref(close,-1)-1`）
- 目标：找到 x 到 y 的映射关系

## 常见模型
1. **线性模型**：OLS（普通最小二乘）、Lasso（正则化因子筛选）。
2. **树模型**：随机森林、LightGBM（微软出品，训练快、内存低、适合大数据）。
3. **神经网络**：MLP（多层感知机）、LSTM（捕捉时序依赖）。

## 训练流程
1. 定义问题（预测M天后的涨跌）。
2. 准备数据（使用[[AlphaDataset]]生成特征和标签）。
3. 清洗处理（缺失值、异常值、归一化）。
4. 拆分数据：训练集（TRAIN）→ 验证集（VALID）→ 测试集（TEST）。
5. 训练模型，监控验证集 L2 误差，早停避免过拟合。
6. 评估特征重要性（split/gain），分析模型稳定性。

## 超参优化
- 使用 [[optuna]] 工具库，定义目标函数（最大化回测Sharpe或最小化L2误差）。
- 支持并行任务，可配置固定和可变超参。

## 预测信号评估
- 将测试集的预测信号视为新因子，使用 [[Alphalens]] 评估分组收益、IC、换手率。
- 生成策略后，再通过回测验证最终绩效（年化收益、最大回撤等）。

## 与 vnpy.alpha 集成
- `AlphaModel` 封装 ML 模型，支持训练、预测和持久化。
- 可与 `AlphaStrategy` 直接对接，形成从特征到交易的流水线。

## 参见
- [[Cross-sectional Multi-factor]]
- [[Factors and Features]]
- [[Alphalens]]
- [[vnpy alpha]]
