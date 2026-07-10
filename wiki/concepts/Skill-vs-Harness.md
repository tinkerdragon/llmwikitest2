---
tags: [concept, Skill, Harness, agent]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程5_自动量化策略工厂.pdf"
---

# Skill vs Harness

在Agent设计中，Skill（技能）和Harness（全流程约束环境）是两种不同的工作流封装方式，各有适用场景。

## 对比维度
| 维度 | Agent Skill | Harness |
|------|-------------|---------|
| **加载方式** | 触发后按需 Read 正文 | `AGENTS.md` 始终在线 |
| **状态管理** | 无状态，Session 结束即失忆 | `log/iterations` 持久化 |
| **流程约束** | 纯文字指导，无物理落点验证 | 目录结构即执行契约，每步有落盘标准 |
| **知识积累** | 按需更新 Skill 文件 | 运行时写 `wiki/lessons`、`strategies` |
| **适用任务** | 单次代码审查、提交规范等短程任务 | 八步 Pipeline 长链路执行、跨 Session 积累记忆 |

## Skill 的局限性
- 过长 Pipeline 容易因上下文超限而丢失中间状态。
- 持久化完全依赖模型自觉，容易漏写 log 或 wiki。
- 跨项目复用需重新适配，语义匹配存在漏载风险。

## Harness 的优势
- **持久化契约**：目录结构规定每一步的输出落点。
- **始终在线的规则**：`AGENTS.md` 每一轮对话可见，保证流程一致性。
- **可审计**：`research` 和 `log` 文件形成可 grep 的轨迹；`cron` 可读取 `wiki/log` 判断任务进度。
- **知识沉淀**：失败教训写入 `lessons`，策略设计存入 `strategies`，形成长期记忆（[[Agent Memory]]）。

## 最佳实践
- 短任务用 Skill，长任务用 Harness。
- 在量化投研中，应构建包含回测脚本、评估标准和知识库的完整 Harness（见[[AI Harness]]、[[Auto Researcher and Factory]]）。

## 参见
- [[AI Harness]]
- [[Auto Researcher and Factory]]
- [[Hermes Agent]]
