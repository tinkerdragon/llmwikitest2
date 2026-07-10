---
title: "Auto Researcher"
tags: [tool, AI, factor-mining]
source_count: 1
---

# Auto Researcher

基于 VNAG 的自动化因子挖掘系统，流程为 Parse → Research → Mine。

- **Parse**：解析 PDF 研报（多模态提取文字、图片）。
- **Research**：深度搜索：阅读摘要 → 问题拆分 → 联网搜索 → 深读来源 → 总结挖掘方向。
- **Mine**：生成候选因子公式 → 回测评估绩效 → 合并更新信息。
- 任务调度：Scan → Parse → Research → Mine → Output。

## 相关链接
- [[VNAG 框架]]
- [[课程4：多因子Quant Lab]]