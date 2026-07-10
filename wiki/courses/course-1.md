---
tags: [course, AI-Harness, environment-setup]
date: 2026-07-12
source: "raw/南方科大量化课程1_Agent Harness.pdf"
---

# 课程1：量化投研的AI Harness环境搭建

本课程由陈晓优于2026-07-09讲授，为AI原生量化研究工作流实战营的第一课，重点介绍如何搭建量化投研所需的AI Harness环境，以及如何使用LLM维护结构化知识库。

## 核心内容

### 1. AI Harness 概念
- **广义学术定义**：模型（Model）+ 约束环境（Harness）+ 智能体（Agent）。
- **狭义业界定义**：可复用的约束环境，包括工具（回测脚本）、技能（回测如何传参）、知识（样本内外分拆），可运行于多种Agent。
- 本课程采用的Harness环境将在后续课程中持续积累与迭代（见[[AI Harness]]）。

### 2. 技术工具栈
- **知识库管理**：[[Obsidian]] + Git
- **编程智能体**：[[Claude Code]]、[[Kilo Code]]
- **代码编辑器**：VS Code + Python、Jupyter、Ruff等插件
- **Python环境**：新手推荐[[VeighNa Studio]]，高手可自行选择

### 3. 环境安装步骤
- 准备干净系统（Windows 11/Server 2025）
- 安装[[VeighNa Studio]] 4.4.0
- 安装VS Code并配置插件
- 安装[[Claude Code]]（需Node.js）及环境变量配置（ANTHROPIC_BASE_URL 指向 DeepSeek API 等）
- 安装[[Kilo Code]]插件，配置Alibaba Token Plan等
- 安装Git和[[Obsidian]]

### 4. Agent的多层记忆体系
- **会话记忆**：本轮会话上下文，窗口长度有限
- **流水记忆**：数据库存储，按需检索（OpenClaw主要特色）
- **指令记忆**：CLAUDE.md / AGENTS.md，定义角色和标准流程
- **知识记忆**：Markdown + 索引目录，结构化知识体系，即[[LLM Wiki]]

### 5. LLM Wiki 与结构化知识库
- 灵感源自Andrej Karpathy的想法：用LLM维护一个可持续成长的结构化知识库。
- 三层结构：
  - **Layer 1 原始资料层（Raw）**：放置论文、书籍、网页、代码等
  - **Layer 2 LLM维护知识库（Wiki）**：由LLM自动生成管理的Markdown文件，按类型分组
  - **Layer 3 使用规范与指挥（Schema）**：CLAUDE.md / AGENTS.md，记录目录结构和操作步骤
- 初始化知识库，放入材料，执行解析，提问创建页面。

### 6. Git版本控制与长期维护
- 注册Gitee，创建仓库；本地克隆，提交修改，推送上云。
- 提交规范：Add/Mod/Fix/Del 前缀。
- 后续课程将持续迭代，将课件、代码、问题、工具纳入Harness。

## 参见
- [[AI Harness]]
- [[Agent Memory]]
- [[LLM Wiki]]
- [[Claude Code]]
- [[Kilo Code]]
- [[Obsidian Git]]
- [[VeighNa Studio]]
