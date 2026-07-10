---
title: "ArrayManager"
tags: [tool, veighna, backtesting]
source_count: 1
---

# ArrayManager
- 缓存固定长度的 K 线数据，提供常用技术指标快速计算（如 SMA、EMA、ATR 等）。
- 在 `on_bar` 中调用 `update_bar` 更新缓存，然后可调用指标函数。

## 相关链接
- [[CTA 策略]]
- [[BarGenerator]]
- [[课程3：CTA 时序策略投研]]