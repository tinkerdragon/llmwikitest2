---
tags: [concept, multi-factor, cross-sectional, Alpha]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程4_多因子Quant Lab.pdf"
---

# 截面多因子选股

截面多因子策略通过在同一时间截面上对股票池进行评分排序，选取预期收益最高的股票组合，以跑赢基准指数。

## 选股逻辑
- 固定股票池 → 计算每只股票的预测分数 → 横向排序 → 买入排名靠前，卖出排名靠后。
- 典型目标：指数增强（相对收益）或市场中性（多头+股指空头，剥离Beta）。

## 发展历程
1. **人工主观选股**：依赖基本面与经验。
2. **单因子选股**：PE、动量、反转、波动率等单一指标。
3. **多因子打分/OLS回归**：标准化、加权合成；线性回归预测收益。
4. **机器学习方法**：Lasso (因子筛选)、LightGBM (非线性关系)、LSTM (时间特性)、DoubleEnsemble (多轮组合)。

## 传统方法瓶颈
- 量纲差异、方向差异、多重共线性、线性假设、异常值敏感、因子数量爆炸。
- ML 方法可自动处理非线性、交互作用和因子筛选，提升预测能力。

## 关键组件
- **因子特征**（[[Factors and Features]]）：量价、财务、另类数据。
- **预测模型**（[[ML Models for Quant]]）：将多因子合成为单一预测信号。
- **策略模板**（`AlphaStrategy`）：根据信号动态调仓。
- **回测引擎**（`BacktestingEngine`）：截面事件驱动回测。
- **绩效评估**：[[Alphalens]] 评价因子/信号，策略层面关注年化收益、超额收益、最大回撤、换手率。

## 实施平台
- [[vnpy alpha]] 模块提供完整闭环：`AlphaDataset`, `AlphaModel`, `AlphaStrategy`, `AlphaLab`。
- 数据下载、因子计算、模型训练、策略回测一体化。

## 参见
- [[Factors and Features]]
- [[ML Models for Quant]]
- [[Alphalens]]
- [[vnpy alpha]]
