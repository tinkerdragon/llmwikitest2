---
title: "VNAG 框架"
tags: [tool, agent, VeighNa, AI]
source_count: 1
---

# VNAG (VeighNa Agent) 框架

VeighNa 团队开发的专用 Agent 框架，提供双核工具（本地 + MCP 工具）统一接口。

## 模块
- `gateway`：AI 接口
- `segmenter`：分段器
- `vector`：向量数据库
- `embedder`：嵌入模型
- `local`：本地工具
- `mcp`：MCP 工具
- `engine`：核心引擎
- `agent`：任务智能体
- `skill`：技能扩展
- `tracer`：日志跟踪

## 能力
- Function Call 注册本地工具
- ReAct 任务循环
- 支持 stream 执行
- 集成 Auto Researcher（PDF 解析、深度搜索、因子挖掘）

## 相关链接
- [[课程4：多因子Quant Lab]]
- [[Auto Researcher]]