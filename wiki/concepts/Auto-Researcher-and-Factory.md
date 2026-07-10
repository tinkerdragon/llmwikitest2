---
tags: [concept, automation, factory, Alpha-mining]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程4_多因子Quant Lab.pdf"
  - "raw/南方科大量化课程5_自动量化策略工厂.pdf"
---

# Auto Researcher 与 策略工厂

Auto Researcher 是[[vnpy.alpha]]中基于 AI 的自动因子挖掘与研究管道，而量化策略工厂则进一步将其扩展为 7x24 无人值守的自动投研系统。

## Auto Researcher 流程
1. **参数配置**：设定数据范围、模型选择、搜索轮数等。
2. **Parse（解析）**：读取研报 PDF，多模态解析生成 Markdown 摘要。
3. **Research（深度研究）**：基于摘要拆分问题，联网搜索相关研究，深读来源网页，总结挖掘方向。
4. **Mine（挖掘评估）**：根据研究方向生成候选因子公式，计算因子绩效（通过[[Alphalens]]），合并更新结果。
5. **Output（结果落地）**：输出可用的因子或策略配置。

## 7x24 自动策略工厂
- 灵感来源：从 Substack 等高质量内容平台获取投研思想。
- 任务流程：寻找灵感 → 落地研究 → 评估结果 → 记忆落地（写入 Wiki） → 持续迭代。
- 底层依赖 [[Hermes Agent]] 的长期记忆和技能进化能力。
- Harness 保证每一步都有落盘标准和可观测性（`cron` 读取 `wiki/log`）。
- 结果通过微信（ClawBot）推送。

## 关键技术
- [[VNAG Framework]]：本地工具和 MCP 工具统一封装，支持 ReAct 循环。
- `queue.py` 任务流水线：Scan → Parse → Research → Mine → Output。
- 优化方向：并发调度、断点续跑、因子版本管理、多AI联动、成本优化。

## 参见
- [[VNAG Framework]]
- [[Hermes Agent]]
- [[Alphalens]]
- [[vnpy alpha]]
- [[Skill vs Harness]]
