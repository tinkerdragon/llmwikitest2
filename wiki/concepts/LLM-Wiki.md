---
tags: [concept, knowledge-management, LLM]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程1_Agent Harness.pdf"
---

# LLM Wiki

LLM Wiki 是由大语言模型自动维护、持续成长的结构化知识库，是[[AI Harness]]的知识层。

## 来源
Andrej Karpathy 提出用 LLM 维护一个可成长的 Wiki，负责所有重复的“体力活”，让人类专注于高层次的思考。

## 三层架构
1. **原始资料层（Raw）**：存放论文、书籍、网页、代码等原始素材，保持不可变。
2. **LLM 维护知识库（Wiki）**：由 LLM 自动生成的 Markdown 文件，按类型分组，包含概念、工具、课程、教训等，通过 [[wikilinks]] 相互连接。
3. **使用规范层（Schema）**：`CLAUDE.md` 或 `AGENTS.md`，记录目录结构、维护规则和操作步骤，约束 LLM 的行为。

## 在量化投研中的应用
- 存放策略模板、因子特征、回测经验等，形成集体记忆。
- 每次新资料导入时，LLM 自动提取关键信息，更新相关页面，标记矛盾，确保知识体系不断累积（如本 Wiki 所示）。
- 结合 Git 实现版本控制，支持团队协作。

## 参见
- [[AI Harness]]
- [[Agent Memory]]
- [[Obsidian Git]]
