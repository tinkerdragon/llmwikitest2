---
tags: [tool, agent, Claude-Code]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程1_Agent Harness.pdf"
  - "raw/南方科大量化课程2_AI驱动的学习流程.pdf"
---

# Claude Code

Claude Code 是 Anthropic 提供的命令行 Agent 工具，适合长流程任务执行，是量化投研 Harness 的核心编程智能体之一。

## 安装与配置
- 需要 Node.js 环境，运行 `npm install -g @anthropic-ai/claude-code`。
- 配置环境变量以使用 DeepSeek 等兼容接口：
  - `ANTHROPIC_BASE_URL`: `https://api.deepseek.com/anthropic`
  - `ANTHROPIC_AUTH_TOKEN`: DeepSeek API Key
  - `ANTHROPIC_MODEL`: `deepseek-v4-pro[1m]`
  - 其他模型 mapping 也可设置。
- 通过终端运行 `claude` 启动交互。

## 在投研中的应用
- 长流程任务执行能力强，可读入多个文件，规划任务后逐步执行。
- 配合 `CLAUDE.md` / `AGENTS.md` 作为指令记忆，自动遵守项目规范。
- 可用于回测脚本生成、代码调试、策略优化。
- 与 [[Kilo Code]] 互补：Claude Code 侧重长流程，Kilo Code 便于多模型交叉验证。

## 注意事项
- 需确保环境变量生效，可通过 Power Shell 验证版本 `claude --version`。
- 大模型可能产生幻觉，需结合[[Reflection]]机制和外部执行反馈。

## 参见
- [[Kilo Code]]
- [[AI Harness]]
- [[Reflection]]
