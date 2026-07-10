---
tags: [concept]
aliases: [结构化知识库]
---
# LLM Wiki

源自 Andrej Karpathy 的思路：用 LLM 维护可成长的结构化知识库。三层架构：
- Layer1：原始资料 Raw
- Layer2：LLM 维护 Wiki（Markdown 文件，分组存储）
- Layer3：使用规范 Schema（AGENTS.md）

结合 [[Obsidian]] 和 [[Git]] 实现版本管理，由 Agent 自动消化资料、创建页面、交叉引用。

相关：[[AI Harness]]、[[Agent Memory System]]、[[Obsidian]]。
