---
title: "自动化策略工厂"
tags: [concept, automation, CTA, Harness, Agent]
source_count: 1
---

# 7x24 自动化量化策略工厂

基于 [[Hermes Agent]] 和 Harness 架构的全自动量化研究流。

## 工作流程
1. **寻找灵感**：从 Substack 等高质量渠道获取投研思路。
2. **落地研究**：自动执行回测，使用 vn-tools 命令。
3. **评估结果**：分析绩效指标，根据 Sharpe 决策表过滤策略。
4. **记忆落地**：将成功/失败教训写入 Wiki（lessons/）。
5. **持续迭代**：定时任务 cron 调度，读取 wiki/log 判断进度。

## 架构要素
- `AGENTS.md`：硬约束，始终在线，定义角色、目录、Pipeline 骨架。
- Wiki 知识库：concepts（API 参考）、lessons（失败经验）、strategies（策略设计）。
- 脚本：保证回测输出格式一致，可被 cron 读取。
- 微信通知：通过 ClawBot 推送进展。

## Skill vs Harness 对比
| 维度 | Agent Skill | CTA Harness |
|------|-------------|-------------|
| 加载方式 | 触发后按需读取正文 | AGENTS.md 始终在线 |
| 状态管理 | 无状态，Session 结束即失忆 | log/iterations 持久化 |
| 流程约束 | 纯文字，无物理落点验证 | 目录结构即执行契约 |
| 知识积累 | 按需更新 Skill 文件 | 运行时写 wiki/lessons |

## 相关链接
- [[Hermes Agent]]
- [[AI Harness]]
- [[课程5：自动化策略工厂]]
- [[vn-tools]]