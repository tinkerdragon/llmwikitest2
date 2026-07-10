---
title: "Hermes Agent"
tags: [tool, agent, Nous-Research, Harness]
source_count: 1
---

# Hermes Agent

由 Nous Research 开发的智能体框架，专注于技能提炼和自我成长，被比喻为“爱马仕”品控的 AI 实现。

## 核心特色
- **长期记忆**：跨会话持久存储，支持向量搜索自动召回。
- **技能生成**：自动从工作流提取技能（Skill）。
- **移动交互**：可通过手机微信接入（结合 ClawBot）。

## 安装与配置
- 下载 Hermes Desktop。
- 配置 API Key，推荐 DeepSeek V4-Pro 模型。
- 在特定目录启动，根据反馈安装依赖。

## 记忆体系
- 会话历史：自动写入。
- 流程指令：系统提示。
- 外部记忆：实时同步，向量搜索。

## 上下文构建
- 系统提示词（SOUL.md, USER.md, MEMORY.md）
- 技能、工具、环境变量动态剪裁。

## 与 OpenClaw 对比
| 特性 | Hermes Agent | OpenClaw |
|------|--------------|----------|
| 语言 | Python | TypeScript |
| 核心定位 | Agent-first | Gateway-first |
| 记忆系统 | 结构化复杂 | 默认简单 |
| 技能体系 | 自我积累进化 | 外部生态接入 |
| 设计哲学 | 围绕学习 Agent 封装 gateway | 围绕 messaging gateway 封装 Agent |

## 应用
- 用于搭建 [[自动化策略工厂]]。
- 结合 vn-tools 实现量化投研自动化。
- 通过微信通知任务进展。

## 相关链接
- [[课程5：自动化策略工厂]]
- [[AI Harness]]
- [[vn-tools]]