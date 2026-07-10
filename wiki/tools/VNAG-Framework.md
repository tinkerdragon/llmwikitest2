---
tags: [tool, VNAG, agent, VeighNa]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程4_多因子Quant Lab.pdf"
  - "raw/南方科大量化课程5_自动量化策略工厂.pdf"
---

# VNAG 框架

VNAG（VeighNa Agent）是韦纳软件开发的专用 Agent 框架，统一封装本地工具和 MCP 工具，为量化投研提供可扩展的智能体基础。

## 核心模块
- **gateway**：AI 接口层，`BaseGateway` 提供 `invoke`、`stream`、`list_models` 等方法。
- **segmenter**：分段器，处理长文本。
- **vector**：向量数据库，支持语义检索。
- **embedder**：嵌入模型，将文本向量化。
- **local**：本地工具，可注册自定义 Python 函数。
- **mcp**：MCP 标准工具接入。
- **engine**：核心引擎，负责工具调度和 ReAct 循环。
- **agent**：任务智能体，处理复杂逻辑。
- **skill**：技能扩展。
- **tracer**：日志跟踪。

## 工具注册与 ReAct 循环
- 继承 `LocalTool` 定义工具名称、描述、参数。
- 通过 `AgentEngine.register_tool` 注册。
- ReAct 任务循环：发起调用 → 模型推理 → 调用工具 → 返回结果 → 更新会话缓存 → 最终结论。
- 支持流式输出。

## 在量化投研中的应用
- vn-tools 工具集：`data_fetch`, `data_overview`, `data_export`, `backtest_run`, `backtest_optimize`, `backtest_report`。
- 驱动 [[Auto Researcher and Factory|Auto Researcher]]，解析研报、联网搜索、生成因子。
- 提供统一接口，本地数据安全，适合本地部署的 Harness。

## 参见
- [[Auto Researcher and Factory]]
- [[vnpy alpha]]
- [[Hermes Agent]]
