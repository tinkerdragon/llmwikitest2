---
tags: [concept]
aliases: [CTA, 时序策略]
---
# CTA 策略

基于[[VeighNa]]的 CTA 策略模板 [[CtaTemplate]]，包含 parameters、variables、回调函数（`on_init`, `on_start`, `on_bar`, `on_stop`）和主动函数（`send_order`, `cancel_order`）。

典型实现：双均线交叉、[[Trend Following]]、[[Trend Breakout]]，结合[[BarGenerator]]、[[ArrayManager]]。

相关：[[Event-driven Backtesting]]、[[Performance Metrics]]、[[Stop Loss/Take Profit]]。
