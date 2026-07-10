---
tags: [concept]
---
# ArrayManager

K线缓存容器，缓存固定长度的数据，提供快速计算常用技术指标的功能。在[[VeighNa]]策略的 `on_bar` 中调用 `am.update_bar` 更新，并用其方法计算指标。

参见 [[BarGenerator]]、[[CTA Strategy]]。
