---
tags: [tool, knowledge-management, Obsidian, Git]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程1_Agent Harness.pdf"
---

# Obsidian + Git 知识管理

[[Obsidian]] 是本地化的 Markdown 笔记软件，配合 Git 实现版本控制和团队协作，是 [[LLM Wiki]] 的承载平台。

## 在 Harness 中的角色
- 打开 Wiki 目录，`index.md` 作为内容索引入口，`log.md` 记录变更历史。
- 利用 [[wikilinks]] 创建概念间的关系网络，形成知识图谱。
- 课程资料、策略心得、经验教训均以 Markdown 形式沉淀。

## Git 版本控制
- 使用 Gitee 等平台创建远程仓库，本地 `clone`，修改后 `commit` 并 `push`。
- 提交信息建议采用 `Add:`, `Mod:`, `Fix:`, `Del:` 前缀。
- 结合持续学习，定期推送更新，形成长期维护的知识库。

## 工作流
1. 初始化知识库，放入原始资料（raw目录）。
2. 由 LLM 自动解析并创建/更新 Wiki 页面。
3. 人工审核后提交 Git，推送上云。
4. 通过 Obsidian 查看索引和关系图。

## 参见
- [[LLM Wiki]]
- [[AI Harness]]
