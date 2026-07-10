---
tags: [concept]
---
# BarGenerator

K线合成器，用于 CTA 策略中：
- 将 tick 数据合成 1 分钟 K 线
- 将 1 分钟 K 线合成任意窗口 K 线

是[[VeighNa]]策略开发的核心辅助类，通常与[[ArrayManager]]配合使用。
