---
tags: [course, agent-factory, Hermes, Skill-vs-Harness]
date: 2026-07-12
source: "raw/南方科大量化课程5_自动量化策略工厂.pdf"
---

# 课程5：从AI原型到可复用研究工作流—自动化量化策略工厂

2026-07-12 陈晓优讲授。本课程深入AI Engineering的三步发展，引入[[Hermes Agent]]，对比Skill与Harness，构建7x24自动量化策略工厂。

## 核心内容

### 1. AI Engineering 三步发展
- **Prompt Engineering**：口头指导式任务描述。
- **Context Engineering**：提供任务必要信息（培训员工查找资料）。
- **Harness Engineering**：搭建自动化生产车间，将工作流程系统化。
- 理论落地：爱马仕的品控、配货、可溯源等管理哲学映射到Harness（品控=幻觉控制，配货=上下文控制等）。

### 2. [[Hermes Agent]]
- 开发团队：Nous Research。
- 主要特色：技能提炼自我成长，长期记忆，跨会话持久存储，自动从工作流提取技能。
- 与OpenClaw对比：Hermes以Agent为核心，记忆结构化更复杂，技能自我积累进化；OpenClaw以Gateway为先。
- 部署方式：Desktop应用或本地启动，配合DeepSeek API。
- 内建记忆体系：会话历史（自动写入+被动检索）、流程指令（按需更新，每轮加载）、外部记忆（实时同步+向量召回）。
- 适合任务：复杂研究项目、长流程执行、技能生成。

### 3. Skill vs Harness ([[Skill vs Harness]])
- 量化投研核心步骤：灵感→数据→开发→回测→优化→报告。
- **Skill的局限性**：description常驻system但正文需触发加载；不适合八步Pipeline长链路执行；无持久状态，Session结束即失忆；容易遗漏log/wiki写入。
- **Harness架构**：
  - `AGENTS.md` 始终在线，定义角色、目录、命令和Pipeline骨架，毕业标准与Sharpe决策表硬编码。
  - Wiki知识库：`concepts`（API/交易模式参考）、`lessons`（失败经验）、`strategies`（策略设计与回测结果）。
  - 文件与脚本：`research`/`log`形成可审计轨迹，回测脚本输出格式一致，cron可读log判断进度。
- 对比维度：加载方式（Skill按需，Harness始终在线）、状态管理（无状态 vs 持久化）、流程约束（纯文字 vs 目录结构即执行契约）、知识积累（按需更新文件 vs 运行时写wiki/lessons）。

### 4. 7x24 自动量化策略工厂
- 流程：寻找灵感 → 落地研究 → 评估结果 → 记忆落地 → 持续迭代。
- 从Substack获取高信噪比投研灵感。
- 结合cron调度与Hermes执行，结果通过微信通知（ClawBot绑定）。

### 5. VNAG框架与Auto Researcher
- [[VNAG Framework]]：VeighNa Agent，统一接口封装本地工具和MCP工具，提供`gateway`, `segmenter`, `vector`, `embedder`, `engine`, `agent`, `skill`等模块。
- 本地工具注册：继承`LocalTool`，通过`register_tool`注册到引擎。
- ReAct任务循环：发起调用→模型推理→调用工具→返回结果→最终结论。
- Auto Researcher管道：Scan→Parse (PDF→Markdown多模态解析)→Research (二次深度搜索、联网检索)→Mine (生成因子公式、评估绩效)→Output。
- 优化方向：并发调度、状态恢复、因子治理、多AI联动、成本优化。

### 6. 学习总结
- “先学会走再学会跑”：评估Agent输出的能力，像领导带团队一样体系化用好AI Agent。
- 持续迭代Wiki，定期对齐整理。

## 参见
- [[AI Harness]]
- [[Skill vs Harness]]
- [[Hermes Agent]]
- [[VNAG Framework]]
- [[Auto Researcher and Factory]]
- [[Agent Memory]]
