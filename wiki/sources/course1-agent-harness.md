---
title: "课程1：量化投研的 AI Harness 环境搭建"
date: 2026-07-09
tags: [course, AI-Harness, environment-setup, VeighNa, Obsidian, Git, Claude-Code, Kilo-Code]
author: "陈晓优"
source: "raw/南方科大量化课程1_Agent Harness.pdf"
---

# 课程1：量化投研的 AI Harness 环境搭建

- **讲师**：陈晓优，上海韦纳软件科技有限公司
- **日期**：2026-07-09

## 摘要
介绍 AI Harness 的广义与狭义定义，强调将模型、约束环境和智能体结合。搭建课程技术栈：
- 知识库管理：[[Obsidian]] + [[Git]]
- 编程智能体：[[Claude Code]]、[[Kilo Code]]
- 代码编辑器：[[VS Code]] 及 Python、Ruff、Jupyter 插件
- Python 环境：[[VeighNa Studio]]（新手）或自选

详解 VeighNa Studio、VS Code、Node.js、Claude Code 的安装，以及 DeepSeek 环境变量配置。介绍 Kilo Code 的 Alibaba Token Plan 使用。

重点讲解 Agent 的多层记忆体系：
- 会话记忆（Session Context）
- 流水记忆（数据库检索）
- 指令记忆（CLAUDE.md / AGENTS.md）
- 知识记忆（Markdown + 索引目录，即 LLM-Wiki）

强调[[LLM Wiki]]作为可成长的结构化知识库，引用 Andrej Karpathy 的思路。结构分为三层：
1. 原始资料层（raw/）
2. LLM 维护知识库（wiki/）
3. 使用规范与指挥（CLAUDE.md / AGENTS.md）

通过消化第一份学习资料，展示初始化知识库、放入原始材料、执行解析、提问创建页面的流程。结合 [[Git]] 实现长期维护，定义 Commit 前缀：Add、Mod、Fix、Del。最后介绍 [[Obsidian]] 的 index.md 和 log.md 使用。

## 关键概念
- [[AI Harness]]
- [[LLM Wiki]]
- [[Agent 记忆体系]]
- [[VeighNa Studio]]
- [[DeepSeek 配置]]
- [[Claude Code]]
- [[Kilo Code]]

## 工具/平台
- [[Obsidian]]
- [[Git]]
- [[VS Code]]
- [[Node.js]]

## 实践练习
- 安装 VeighNa Studio、VS Code、Claude Code、Kilo Code
- 配置 DeepSeek API 环境变量
- 初始化 Wiki 知识库并提交到 Gitee
- 用 Git 进行版本管理，实践 Add/Mod/Fix/Del 提交规范