---
tags: [concept, AI-Harness, Agent]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程1_Agent Harness.pdf"
  - "raw/南方科大量化课程5_自动量化策略工厂.pdf"
---

# AI Harness

AI Harness 是对智能体（Agent）施加约束并提供能力的可复用环境，使模型能够可靠地执行量化投研等复杂任务。

## 广义与狭义
- **广义**：模型（Model）+ Harness（约束环境）+ Agent（智能体）。Harness 负责提供工具、技能和知识，确保Agent输出符合预期。
- **狭义（业界）**：一套可运行于多种Agent的标准化环境，包含工具（回测脚本、API）、技能（传参规范、评估流程）和知识（样本内外拆分、历史教训）。

## Harness Engineering 的三步发展
1. **Prompt Engineering**：口头描述任务。
2. **Context Engineering**：提供任务上下文和信息源。
3. **Harness Engineering**：构建自动化流水线，将工作流程系统化（类比爱马仕品控、配货、溯源）。

## Harness 的核心要素
- **AGENTS.md / CLAUDE.md**：始终在线的指令记忆，定义角色、目录结构、Pipeline骨架、毕业标准等。
- **知识库（Wiki）**：结构化的 Markdown 知识体系，由LLM维护，包含概念、经验教训、策略记录（见[[LLM Wiki]]）。
- **工具与脚本**：回测脚本、数据获取、参数优化等可执行组件。
- **技能（Skills）**：按需加载的特定工作流，但长链路任务依赖 Harness 的持久化状态和目录契约（见[[Skill vs Harness]]）。

## 实施案例
- 在课程中，学员通过[[Claude Code]]或[[Kilo Code]]与 Harness 交互，实现CTA策略开发（[[CTA Strategy Development]]）和多因子Alpha研究（[[vnpy alpha]]）。
- [[Hermes Agent]] 提供了一种以 Agent 为中心的 Harness 实现，内置长期记忆和技能自我进化。

## 参见
- [[Skill vs Harness]]
- [[Agent Memory]]
- [[LLM Wiki]]
