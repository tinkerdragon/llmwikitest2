---
tags: [tool, agent, Kilo-Code]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程1_Agent Harness.pdf"
  - "raw/南方科大量化课程2_AI驱动的学习流程.pdf"
---

# Kilo Code

Kilo Code 是 VS Code 插件，提供多模型对话和工具调用能力，尤其擅于多模型交叉验证和代码辅助。

## 安装与配置
- 在 VS Code 插件市场安装。
- 配置提供商：如 Alibaba Token Plan，填入 API Key，并在底部模型下拉框选择常用模型。
- 可通过聊天交互测试连通性。

## 主要用途
- 多模型思考交叉验证（[[Reflection]]），可快速对比不同模型的输出。
- 结合工具调用（Function Call）执行代码校验，切换至 Code 模式进行策略开发。
- 与 [[Claude Code]] 形成互补：Claude Code 适合长流程批量任务，Kilo Code 便于分析和验证。

## 在 Harness 中的角色
- 作为编程 Agent，辅助理解代码、修改策略、运行测试。
- 利用多模型互证降低幻觉风险。

## 参见
- [[Claude Code]]
- [[AI Harness]]
- [[Reflection]]
