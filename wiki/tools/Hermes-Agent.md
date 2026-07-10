---
tags: [tool, agent, Hermes]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程5_自动量化策略工厂.pdf"
---

# Hermes Agent

Hermes Agent 是由 Nous Research 开发的智能体框架，以 Agent 为核心，具备技能提炼自我成长和长期记忆能力。

## 特点
- **开发语言**：Python
- **核心定位**：Agent-first，围绕学习型 Agent 构建 gateway。
- **记忆系统**：结构化更复杂，支持会话历史、流程指令、外部记忆等（见[[Agent Memory]]）。
- **技能体系**：能从工作流中自动提取技能，实现自我积累进化。
- **长期记忆**：跨会话持久存储，适合复杂研究项目。

## 部署
- 提供 Hermes Desktop 应用，或从特定目录启动。
- 配置 DeepSeek API 作为后端模型。
- 可安装额外库以优化。

## 在量化投研中的应用
- 作为 7x24 自动策略工厂的调度大脑，执行多步骤投研 Pipeline。
- 通过微信绑定推送进展。
- 与 [[VNAG Framework]] 相比，更侧重任务级自动化；两者可互补。

## 对比 OpenClaw
| Hermes Agent | OpenClaw |
|--------------|----------|
| Python | TypeScript |
| Agent-first | Gateway-first |
| 结构化复杂记忆 | 默认简单记忆 |
| 自我积累技能 | 外部生态接入 |
| packages a gateway around a learning agent | packages an agent around a messaging gateway |

## 参见
- [[Agent Memory]]
- [[Skill vs Harness]]
- [[Auto Researcher and Factory]]
