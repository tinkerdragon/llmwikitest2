---
title: "LLM Wiki"
tags: [concept, knowledge-management, obsidian, wiki]
source_count: 2
---

# LLM Wiki（大型语言模型维护的知识库）

由 Andrej Karpathy 提出：用 LLM 维护一个可持续成长的结构化知识库，负责重复的“体力活”。

## 三层结构
1. **原始资料层（raw/）**：放置收集来的论文、书籍、网页、代码、数据等，只读。
2. **LLM 维护知识库（wiki/）**：由 LLM 自动生成管理的 Markdown 文件，按类型分组。
3. **使用规范与指挥（CLAUDE.md / AGENTS.md）**：记录目录结构、维护步骤、使用方法。

## 在本项目中的实现
- 使用 [[Obsidian]] 作为 Wiki 前端，支持 [[wikilinks]] 双向链接和图谱视图。
- 所有 wiki 页面带有 YAML 前置元数据（tags, dates, source_count 等）方便 [[Dataview]] 查询。
- 索引文件 `wiki/index.md` 提供内容目录，日志文件 `wiki/log.md` 记录变更历史。
- 工作流：当新的原始资料（raw/ 目录下 PDF 或文本）被消化时，LLM 提炼关键信息，创建或更新摘要页面，更新实体/概念页面，刷新索引和日志。

## 最佳实践
- 定期对齐整理页面，确保每个页面内容清晰易懂。
- 交叉引用 [[wikilinks]] 形成网络，发现矛盾立即标记。
- 使用 Git 进行版本管理，提交前缀约定：Add / Mod / Fix / Del。

## 相关链接
- [[AI Harness]]
- [[课程1：量化投研的 AI Harness 环境搭建]]
- [[Obsidian]]