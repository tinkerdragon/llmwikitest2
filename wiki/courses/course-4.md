---
tags: [course, multi-factor, ML, Alpha, vnpy]
date: 2026-07-12
source: "raw/南方科大量化课程4_多因子Quant Lab.pdf"
---

# 课程4：多因子Quant Lab

2026-07-11 陈晓优主讲，聚焦于[[vnpy.alpha]]模块实现截面多因子选股策略，从单因子到机器学习合成信号，并引入Auto Researcher自动因子挖掘。

## 核心内容

### 1. 最终目标：跑赢市场
- 获取超额收益（Alpha），策略组合收益 > 市场基准（沪深300/中证500/中证1000）。
- 两类典型策略：指数增强（相对收益）、市场中性（多头+股指空头，剥离Beta）。

### 2. 截面选股的基本逻辑
- 同一截面排序：固定股票池，计算分数，横向排序，买入排名靠前的股票。
- 发展历程：人工主观 → 单因子 → 多因子打分/OLS回归 → ML机器学习（[[Cross-sectional Multi-factor]]）。

### 3. vnpy.alpha 完整投研闭环
- 模块结构：`dataset`（因子数据）、`model`（预测模型）、`strategy`（组合策略）、`lab`（管理服务）、`logging`。
- 投研流程：数据准备 → 特征提取 → 模型训练 → 信号预测 → 策略回测 → 结果分析。
- 数据下载流程：选取指数 → 下载成分变化 → 下载成分股历史行情；支持`save_component_data`、`datafeed.query_bar_history`等。
- 合约要素管理：佣金、乘数、最小跳价。

### 4. 因子特征与数据集
- **因子定义**：金融量化中解释收益率的变量，ML中作为输入变量。
- **分类**：量价（技术指标、时序统计、日内高频）、财务/基本面、另类（新闻、社交媒体）。
- **数据来源**：付费数据服务、自研爬虫。
- [[AlphaDataset]]模板类：构造入参（原始数据、拆分时段、处理器类型）；子类继承添加特征（`add_feature`）、设置标签（`set_label`）、添加处理器；功能：`prepare_data`、`fetch_xxx`、`show_xxx`。
- 表达式计算因子：纯数学表达式（如`(close-open)/open`）或Polars表达式，配合时序算子（`ts_delay`, `ts_mean`）和截面算子（`cs_rank`, `cs_mean`）。
- **价格归一化**：避免前复权包含未来信息，统一将回测开始日价格调整为1。
- 数据处理器：缺失值填充、异常值替换、归一化等。

### 5. ML预测标签与因子评估
- 目标价格：close或VWAP，计算形式如 `ref(close, -3)/ref(close, -1)-1`。
- 使用[[Alphalens]]评估因子和预测信号：分组平均收益、累计收益、IC序列、换手率。

### 6. ML模型在量化选股中的应用
- 监督学习：特征x → 标签y。
- 模型选择：线性模型（OLS, Lasso），树模型（LightGBM），神经网络（MLP, LSTM）。
- LightGBM特点：训练快、内存低、微软开发。
- 训练流程：定义问题 → 准备数据 → 清洗 → 拆分（Train/Valid/Test）→ 训练 → 评估（L2误差、早停）→ 特征重要性（split/gain）。
- 使用[[optuna]]进行超参优化。

### 7. 截面策略开发与交易执行
- 基于[[AlphaStrategy]]模板：`get_signal`, `get_cash`, `set_target`, `execute_trading`；动态调仓，先卖出后买入。
- [[BacktestingEngine]]细节：信号切片查询、全天封版处理、资金实时计算。
- 实盘执行：算法服务（卡方、非凸）、文件扫单（QMT, PB）、自建系统（XTP, 华鑫奇点）。
- 目标执行价：收盘价（易回测但实盘滑点大）、VWAP（更贴近实盘）。

### 8. Auto Researcher 自动因子挖掘
- 参数配置 → 放入研究文档 → 启动挖掘任务 → 查看因子结果。
- 流程：Parse（解析PDF）→ Research（深度搜索）→ Mine（生成候选因子并评估）→ 落地。
- [[VNAG]]框架：双核工具（本地&MCP），统一接口，核心引擎与智能体。

## 参见
- [[Cross-sectional Multi-factor]]
- [[Factors and Features]]
- [[ML Models for Quant]]
- [[Alphalens]]
- [[vnpy alpha]]
- [[VNAG Framework]]
- [[Auto Researcher and Factory]]
