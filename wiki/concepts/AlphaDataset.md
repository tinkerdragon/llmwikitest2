---
tags: [concept]
---
# AlphaDataset

[[vnpy.alpha]] 数据集模板类，接收原始量价数据、拆分时段和处理器类型。子类通过 `add_feature`、`set_label`、`add_processor` 构建因子与标签，`prepare_data` 生成训练数据。

支持特征处理器（缺失值、归一化等），价格归一化避免前复权未来函数问题。

参见 [[Factor]]、[[Feature Engineering]]、[[Label (ML)]]。
