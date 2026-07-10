---
title: "vnpy.alpha 多因子模块"
tags: [tool, vnpy, alpha, factor, machine-learning]
source_count: 1
---

# vnpy.alpha

VeighNa 的多因子量化投研模块，实现从数据到策略的完整闭环。

## 模块结构
- `dataset`：因子数据（AlphaDataset）
- `model`：预测模型（AlphaModel）
- `strategy`：组合策略（AlphaStrategy）
- `lab`：数据管理（AlphaLab）
- `logging`：日志

## AlphaDataset 数据集模板
- 构造入参：原始量价数据、拆分时段、处理器类型。
- 子类继承实现 `add_feature`（添加特征）、`set_label`（设置标签）、`add_processor`。
- 功能函数：`prepare_data`, `fetch_xxx`, `show_xxx`。

## AlphaLab 实验室
- 投研数据管理：历史数据下载、指数成分、合约要素。
- 数据下载流程：确认指数 → 下载成分变化 → 下载历史行情 → 保存到本地。
- 函数：`save_component_data`, `datafeed.query_bar_history`, `lab.save_bar_data`。
- 批量读取：`load_bar_df`。
- 成分筛选：`load_component_symbols`, `load_component_filters`。

## 因子特征
- 类型：量价、财务、另类数据。
- 表达式计算：支持纯数学表达式（简单）和 Polars 表达式（高性能）。
- 算子库：时序算子（ts_delay, ts_mean）、截面算子（cs_rank, cs_mean）。
- 价格归一化：解决前复权未来函数问题。
- 处理器：缺失值处理、归一化、去极值等。

## AlphaStrategy
- 模板：`on_init`, `on_bars`, `on_trade` 回调，`get_signal`, `execute_trading` 主动函数。
- 动态调仓：获取信号排序 → 生成卖出和买入清单 → 执行交易。
- 目标执行价建议 VWAP。

## 交易执行方式
- 算法服务（卡方、非凸、自诚等）。
- 文件扫单（QMT、PB、Matic）。
- 自建系统（XTP、奇点、HFT）。

## 相关链接
- [[多因子模型]]
- [[AlphaModel]]
- [[AlphaStrategy]]
- [[课程4：多因子Quant Lab]]
- [[VeighNa]]