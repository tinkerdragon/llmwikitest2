---
title: "Agent 记忆体系"
tags: [concept, agent, memory]
source_count: 2
---

# Agent 多层记忆体系

## 四层记忆（课程1 提出）
1. **会话记忆**（Session Memory）：当前对话的上下文窗口，长度有限。
2. **流水记忆**（Stream Memory）：数据库存储，按需检索（OpenClaw 的主要特色）。
3. **指令记忆**（Instruction Memory）：`CLAUDE.md` / `AGENTS.md`，定义角色和标准流程。
4. **知识记忆**（Knowledge Memory）：Markdown + 索引目录，结构化的知识体系持续迭代（即本 Wiki）。

## Hermes Agent 的内建记忆（课程5 扩展）
- 会话历史：自动写入，查询工具被动检索。
- 流程指令：按需更新，系统提示每轮加载。
- 外部记忆：实时同步，向量搜索自动召回。
- 适用于复杂研究项目、长期记忆、技能生成。

## 实现要点
- 指令记忆（AGENTS.md）始终加载，作为硬性约束。
- 知识记忆通过 Obsidian Wiki 维护，支持 [[wikilinks]] 关联。
- 日志记录（log.md）提供审计轨迹，支持定时任务判断进度。

## 相关链接
- [[AI Harness]]
- [[Hermes Agent]]
- [[LLM Wiki]]
- [[课程1：量化投研的 AI Harness 环境搭建]]
- [[课程5：自动化策略工厂]]