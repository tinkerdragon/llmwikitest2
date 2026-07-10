---
tags: [concept, multifactor, alpha, ML]
date: 2026-07-24
---
# Multifactor Stock Selection (多因子截面选股)

通过多个因子的综合打分对股票池排序，达到指数增强或市场中性目的。
发展：人工选股 -> 单因子 -> 多因子打分/OLS -> ML（Lasso, LightGBM, LSTM等）。

关键环节：
- 因子特征：量价、基本面、另类数据，使用表达式算子（时序cs_rank等）计算，并归一化。
- [[AlphaLab]]：[[vnpy.alpha]]模块，管理数据、模型、回测。
- 评估：[[Alphalens]]分析分组收益、IC、换手率。
- 模型训练：[[LightGBM]]等，数据集拆分Train/Valid/Test，特征重要性。
- 回测：[[AlphaStrategy]]模板，动态调仓，交易执行考虑VWAP。
- 超参优化：[[Optuna]]。
- 自动化：[[Auto Researcher]]解析研报生成因子。

关联页面：[[sources/course4_multifactor_quant_lab|课程4]] [[AlphaLab]] [[Alphalens]] [[LightGBM]] [[Optuna]] [[Auto Researcher]]