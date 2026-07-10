---
title: "BarGenerator"
tags: [tool, veighna, backtesting]
source_count: 1
---

# BarGenerator
- 作用：将 Tick 合成为 1 分钟 K 线，再将 1 分钟 K 线合成为任意周期 K 线（如 5 分钟、15 分钟）。
- 在 CTA 策略的 `on_init` 中实例化，配合 ArrayManager 使用。

## 相关链接
- [[CTA 策略]]
- [[ArrayManager]]
- [[课程3：CTA 时序策略投研]]