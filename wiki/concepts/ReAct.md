---
tags: [concept]
---
# ReAct 任务循环

ReAct (Reasoning + Acting) 模式：发起调用 → 模型推理 → 调用工具 → 返回结果 → 迭代直至得出最终结论，期间保持会话缓存。[[VNAG]] AgentEngine 支持 stream 方式实现此循环。

参见 [[Function Call]]、[[VNAG]]。
