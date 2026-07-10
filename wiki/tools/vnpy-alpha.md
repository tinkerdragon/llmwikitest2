---
tags: [tool, vnpy, Alpha, multi-factor]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程4_多因子Quant Lab.pdf"
---

# vnpy.alpha 模块

vnpy.alpha 是 vnpy 中专为截面多因子策略设计的模块，涵盖数据管理、特征工程、ML 模型训练和策略回测的全流程。

## 整体结构
- **dataset**：因子数据管理，`AlphaDataset` 模板类提供特征添加、标签设置、数据处理器（缺失值、归一化等）。
- **model**：预测模型封装，支持线性模型、LightGBM、LSTM 等，提供训练、预测接口。
- **strategy**：组合策略，`AlphaStrategy` 模板实现动态调仓截面选股。
- **lab**：实验室管理服务，负责数据下载、指数成分维护、合约要素等。
- **logging**：日志记录。

## 关键流程
1. 通过 `AlphaLab` 下载指数成分和股票行情数据。
2. 继承 `AlphaDataset`，用表达式或自定义方法添加因子特征，设置未来收益标签，配置处理器。
3. 调用 `prepare_data()` 生成训练数据。
4. 使用 `AlphaModel` 训练模型，评估特征重要性，计算预测信号。
5. 编写 `AlphaStrategy`，根据信号排序调仓。
6. 运行 `BacktestingEngine` 进行事件驱动回测。

## 特性
- 内置价格归一化，杜绝前复权未来信息。
- 丰富的数据处理器：`cs_fill_na`, `process_ts_norm`, `process_cs_norm` 等。
- 与 [[Alphalens]] 深度集成，支持单因子和预测信号的绩效评估。
- 支持 [[Auto Researcher and Factory|Auto Researcher]] 自动因子挖掘。

## 参见
- [[Cross-sectional Multi-factor]]
- [[Factors and Features]]
- [[ML Models for Quant]]
- [[Alphalens]]
- [[VeighNa Platform]]
