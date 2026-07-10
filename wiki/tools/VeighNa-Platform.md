---
tags: [tool, VeighNa, vnpy, CTA, backtesting]
date: 2026-07-12
sources:
  - "raw/南方科大量化课程1_Agent Harness.pdf"
  - "raw/南方科大量化课程2_AI驱动的学习流程.pdf"
  - "raw/南方科大量化课程3_CTA量化投研.pdf"
  - "raw/南方科大量化课程4_多因子Quant Lab.pdf"
---

# VeighNa 平台

VeighNa 是面向量化交易的一体化平台，提供从数据、回测到实盘的全套解决方案，核心 Python 框架名为 vnpy。

## 主要组件
- **VeighNa Studio**：新手友好的一键安装包，包含 IDE、数据管理、回测和实盘模块。
- **vnpy 核心框架**：事件驱动引擎，提供 `BaseEngine`, `MainEngine` 等基类。
- **CTA 策略模块** (`vnpy_ctastrategy`)：支持[[CTA Strategy Development]]，提供 `CtaTemplate`, `BacktestingEngine`, `StrategyEngine`，以及 `BarGenerator`, `ArrayManager` 等辅助工具。
- **Alpha 模块** (`vnpy.alpha`)：多因子截面策略，包含 `AlphaDataset`, `AlphaModel`, `AlphaStrategy`, `AlphaLab`（见[[vnpy alpha]]）。
- **DataManager**：历史数据导入、管理、导出。
- **其他模块**：价差交易、期权、算法交易等。

## 环境部署
- 推荐安装 VeighNa Studio 4.4.0 于 Windows 系统。
- 配合 VS Code 开发，配置 Python 插件和 Ruff。
- 数据下载：CSV 导入或通过 `datafeed` 模块获取。
- 策略文件放置在用户目录下的 `strategies` 文件夹中。

## 回测与实盘
- 事件驱动回测（[[Event-Driven Backtesting]]），一套代码覆盖回测到实盘。
- 提供 CtaBacktester 图形界面进行回测和参数优化。
- 支持连接 SimNow（仿真环境）和实盘柜台。

## 社区与资源
- VeighNa 社区公众号：vnpy-community，提供教程、经验分享、公告。
- 开源项目，持续迭代。

## 参见
- [[CTA Strategy Development]]
- [[vnpy alpha]]
- [[Event-Driven Backtesting]]
- [[Claude Code]]
- [[Kilo Code]]
