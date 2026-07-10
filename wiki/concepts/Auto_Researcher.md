---
tags: [concept, auto-researcher, factor-mining]
date: 2026-07-24
---
# Auto Researcher

基于[[VNAG]]的自动因子挖掘工具。流程：Parse（多模态解析研报PDF）→ Research（深度联网搜索）→ Mine（生成候选因子并[[Alphalens]]评估）→ Output。通过queue.py管理任务。

配置：解析/研究/挖掘的模型选择，搜索轮数，数据范围等。

未来方向：并发调度、断点续跑、因子版本管理。

关联：[[sources/course4_multifactor_quant_lab|课程4]] [[VNAG]]