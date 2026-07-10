---
tags: [concept, skill, harness]
date: 2026-07-24
---
# Agent Skill vs Harness

对比维度：
- 加载方式：Skill按需触发，描述常驻但正文需匹配读取；Harness通过[[AGENTS.md]]始终在线。
- 状态管理：Skill无状态，Session结束即失忆；Harness持久化log/iterations。
- 流程约束：Skill纯文字，无物理落点验证；Harness目录结构即执行契约。
- 知识积累：Skill按需更新Skill文件；Harness运行时写wiki/lessons。

Skill适合单次代码审查或提交规范，不适合长链路Pipeline和跨Session积累。Harness才是7x24自动化工厂的基础。

详见 [[sources/course5_automated_strategy_factory|课程5]]。