---
title: "课程5：从 AI 原型到可复用研究工作流：自动化量化策略工厂"
date: 2026-07-12
tags: [course, AI-Engineering, Harness, Hermes-Agent, automation, CTA]
author: "陈晓优"
source: "raw/南方科大量化课程5_自动量化策略工厂.pdf"
---

# 课程5：从 AI 原型到可复用研究工作流：自动化量化策略工厂

- **讲师**：陈晓优
- **日期**：2026-07-12

## 摘要
提出 AI Engineering 三步发展：Prompt Engineering → Context Engineering → Harness Engineering。类比爱马仕品控，构建 Hermes Agent（Nous Research），与 OpenClaw 对比。

详细介绍 Hermes Agent：
- 部署、配置 API Key（推荐 DeepSeek V4-Pro）
- 内建记忆体系：会话历史、流程指令、系统提示、外部记忆
- 适合复杂研究项目、长期记忆、技能生成、移动交互
- 灵活的上下文构建：系统提示词、SOUL.md、USER.md、MEMORY.md、技能、工具、环境

量化投研核心步骤：寻找灵感 → 准备数据 → 策略开发 → 历史回测 → 参数优化 → 编写报告。使用 vn-tools 的 data_fetch、data_overview、data_export、backtest_run、backtest_optimize、backtest_report 命令。

强调 Skill 的实际限制：Skill 并非万能，不适合八步 Pipeline 长链路执行，不适应跨 Session 积累记忆。实际任务需要持久化落盘、精确参数一致性和失败教训沉淀。

展示当前 CTA Harness 架构：
- `AGENTS.md`：项目骨架和约束始终在线
- Wiki 知识库：concepts、lessons、strategies
- 文件与脚本：research、log 审计轨迹
- 对比 Agent Skill 与 CTA Harness：状态管理、流程约束、知识积累

实现 7x24 自动量化策略工厂：从 Substack 获取灵感，定时执行任务，结果微信通知（ClawBot 绑定）。

## 关键概念
- [[Harness Engineering]]
- [[Hermes Agent]]
- [[OpenClaw]]
- [[Skill 与 Harness 对比]]
- [[自动化策略工厂]]
- [[Agent 记忆体系]]

## 工具/平台
- [[Hermes Agent]]
- [[vn-tools]]
- [[Substack]]
- [[ClawBot]]

## 实践练习
- 部署 Hermes Agent
- 配置 vn-tools 命令
- 搭建 CTA Harness 项目结构
- 实现定时任务并通过微信通知