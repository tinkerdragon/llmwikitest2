---
tags: [concept]
---
# Auto Researcher

课程4中的自动因子挖掘模块，属于 [[VNAG]] 的一部分。流程：
- Parse：多模态解析研报 PDF
- Research：问题拆解、联网搜索、深度阅读
- Mine：生成候选因子、评估绩效、合并更新

通过 queue.py 串行执行，可扩展并发、断点续跑、因子治理。

相关：[[VNAG]]、[[Factor]]、[[Alphalens]]。
