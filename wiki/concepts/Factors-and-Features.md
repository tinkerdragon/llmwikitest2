---
tags: [concept, factors, features, data]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程4_多因子Quant Lab.pdf"
---

# 因子与特征

因子（Factor）是能够解释资产收益率的变量，在机器学习中被称为特征（Feature），是预测模型的输入。

## 因子分类
- **量价类**：技术指标（SMA、RSI等）、时序统计（偏度、峰度）、日内高频（订单流）。
- **财务/基本面**：估值、盈利、成长、杠杆等财报数据。
- **另类数据**：新闻情绪、社交媒体、市场微观结构。

## 数据来源
- **数据服务商**：付费购买整理好的特征数据。
- **自研爬虫**：下载、解析、存储，投入人力成本较高。

## 因子计算
- **表达式计算**：支持纯数学表达式（如 `(close-open)/open`）和 Polars 高性能表达式。
- **算子库**：
  - 时序算子：`ts_delay`, `ts_mean`（同一合约不同时间戳）。
  - 截面算子：`cs_rank`, `cs_mean`（同一时间戳不同合约）。
- **价格归一化**：为避免前复权含未来信息，将研究开始日价格统一调整为1。
- **数据处理器**：缺失值填充（`process_fill_na`）、异常值处理（`process_replace_inf`）、时序/截面归一化（`process_ts_norm`, `process_cs_norm`）等。

## 在 vnpy.alpha 中的实现
- `AlphaDataset` 类提供 `add_feature` 添加表达式特征，`add_processor` 添加处理步骤。
- 可结合 `Alphalens` 对单因子进行绩效分析（分组收益、IC、换手率）。

## 因子转变为 ML 特征
- 多个基础因子通过 ML 模型合成为最终预测信号（单因子），再由 [[Alphalens]] 评估。

## 参见
- [[Cross-sectional Multi-factor]]
- [[ML Models for Quant]]
- [[Alphalens]]
- [[vnpy alpha]]
