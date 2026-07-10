---
tags: [concept]
---
# AlphaModel

[[vnpy.alpha]] 中负责 ML 模型训练与预测的模块。支持[[LightGBM]]等算法，训练集/验证集/测试集拆分，早停防止过拟合，输出特征重要性（split/gain）。训练后生成预测信号供策略使用。

参见 [[LightGBM]]、[[Optuna]]、[[AlphaStrategy]]。
