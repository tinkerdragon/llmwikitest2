---
tags: [concept]
aliases: [Prediction Label, 预测标签]
---
# ML 预测标签

监督学习中的目标变量，例如未来 M-N 天的涨跌幅（ref(close,-3)/ref(close,-1)-1）。目标价格可选择 close 或 vwap（更贴近实盘）。在[[AlphaDataset]]中通过 `set_label` 设定。

参见 [[AlphaModel]]、[[AlphaDataset]]。
