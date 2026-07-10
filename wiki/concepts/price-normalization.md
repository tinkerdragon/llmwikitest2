---
title: "价格归一化"
tags: [concept, data-processing, future-function]
source_count: 1
---

# 价格归一化
- 前复权 K 线存在未来函数问题（低价股表象）。
- 解决方案：每次计算 Dataset 时，将开始日的所有股票价格调整为 1。
- vnpy.alpha 在运行时进行归一化，避免回测精度问题和数据更新麻烦。

## 相关链接
- [[vnpy.alpha]]
- [[AlphaDataset]]
- [[课程4：多因子Quant Lab]]