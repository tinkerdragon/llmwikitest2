---
title: "课程4：多因子Quant Lab 工作流实战"
date: 2026-07-11
tags: [course, multi-factor, alpha, vnpy, machine-learning, Alphalens]
author: "陈晓优"
source: "raw/南方科大量化课程4_多因子Quant Lab.pdf"
---

# 课程4：多因子Quant Lab 工作流实战

- **讲师**：陈晓优
- **日期**：2026-07-11

## 摘要
围绕 vnpy.alpha 模块，讲解截面选股策略的完整投研流程。目标：获取超额收益，实现指数增强（相对收益）或市场中性（剥离 Beta，绝对收益）。核心逻辑为在同一天对固定股票池计算分数、横向排序、买入排名靠前的股票。

发展脉络：人工主观选股 → 单因子选股 → 多因子打分 → OLS 线性回归 → ML 机器学习。

详细内容：
- **因子绩效评价**：`Alphalens` 工具的分组平均收益、IC 时序、因子换手率。
- **传统多因子方法**：打分法（标准化、方向统一、加权求和）和 OLS 线性回归。瓶颈：量纲差异、方向差异、多重共线性、线性假设、异常值、因子数量多。
- **ML 方法**：Lasso 进行正则化因子筛选；LightGBM 挖掘非线性关系；LSTM 挖掘时间特性；DoubleEnsemble 多轮 ML 组合学习。ML 模型的输出视为合成后的最终单因子预测信号，再次用 Alphalens 评价。
- **vnpy.alpha 投研闭环**：`AlphaDataset`（数据因子）、`AlphaModel`（ML 模型）、`AlphaStrategy`（调仓策略）、`BacktestingEngine`（事件回测）。
- **AlphaLab 实验室**：数据下载（指数成分、历史行情、合约要素）、数据集准备工作、特征添加、标签设置、处理器应用（缺失值、归一化）。
- **因子特征类型**：量价（技术指标、时序统计、日内高频）、财务/基本面、另类数据。数据来源：付费数据服务或爬虫。
- **Alpha101 量价类特征**：基于表达式（Polars 表达式高效）和算子库（时序算子 ts_delay, ts_mean；截面算子 cs_rank, cs_mean）。价格归一化方案避免前复权未来函数。
- **ML 预测标签**：目标价格可选择 close 或 vwap；计算形式如未来 N-M 日涨幅。
- **模型训练流程**：拆分训练集、验证集、测试集；以 LightGBM 为例，展示特征重要性分析（split/gain）；模型评估 L2 误差与早停；预测信号绩效分析。
- **策略端**：`AlphaStrategy` 开发模板，动态调仓实现，回测引擎细节（信号查询、委托撮合、资金计算）。
- **超参优化**：使用 Optuna 工具库。
- **交易执行**：算法服务、文件扫单、自建系统。目标执行价格建议 VWAP。

最后介绍 Auto Researcher 和 VNAG 框架（VeighNa Agent），包含 gateway、segmenter、vector、embedder、local、mcp、engine、agent 等模块。展示 Function Call 本地工具注册、ReAct 循环、PDF 解析、深度研究、因子挖掘等 AI 驱动流程。

## 关键概念
- [[截面选股策略]]
- [[指数增强]] / [[市场中性]]
- [[多因子模型]]
- [[Alphalens]]
- [[LightGBM]]
- [[Lasso]]
- [[价格归一化]]
- [[AlphaDataset]]
- [[AlphaModel]]
- [[AlphaStrategy]]
- [[Auto Researcher]]
- [[VNAG 框架]]

## 工具/平台
- [[vnpy.alpha]]
- [[Optuna]]
- [[VeighNa Lab]]

## 实践练习
- 搭建 vnpy.alpha 环境并运行示例
- 使用 AlphaLab 下载数据、构建数据集
- 训练 LightGBM 模型并评估预测信号
- 使用 Optuna 进行超参优化
- 体验 Auto Researcher 的 PDF 解析与因子挖掘