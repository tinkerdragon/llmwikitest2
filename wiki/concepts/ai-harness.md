---
title: "AI Harness"
tags: [concept, AI, agent, quant]
source_count: 3
---

# AI Harness

## 定义
- **广义**（学术定义）：模型（大模型）+ 约束环境（Harness）+ 智能体（Agent）。
- **狭义**（业界定义）：可运行于多种 Agent 的量化工具集，包含工具（如历史回测脚本）、技能（回测传参方式）、知识（样本内外分拆），类似于量化策略的“马鞍”。

## 发展路径
根据课程5，AI Engineering 的发展：
1. **Prompt Engineering**：如何把任务说清楚
2. **Context Engineering**：如何提供任务必要信息
3. **Harness Engineering**：如何搭建自动化生产车间

类比：爱马仕的品控、配货、工艺身份证等，相当于 AI Harness 的幻觉控制、上下文控制、渐进披露、长期记忆。

## 我们的 Harness
- 技术栈：[[Obsidian]] + [[Git]] → 知识库管理；[[Claude Code]] / [[Kilo Code]] → 编程智能体。
- 增强约束：语言规范、类型提示、质量检查、任务执行规则（见 [[课程2：AI Agent 驱动的量化学习流程]]）。
- 工作流目录结构即执行契约（见 [[课程5：自动化策略工厂]]）。

## 在量化投研中的应用
- 回测：提供事件驱动回测引擎，统一策略模板（CtaTemplate）。
- 多因子：vnpy.alpha 的投研闭环（[[AlphaDataset]] → [[AlphaModel]] → [[AlphaStrategy]]）。
- 自动化：从 Substack 灵感捕获到 7x24 策略工厂（[[课程5：自动化策略工厂]]）。

## 相关链接
- [[LLM Wiki]]
- [[Harness Engineering]]
- [[课程1：量化投研的 AI Harness 环境搭建]]
- [[课程5：自动化策略工厂]]