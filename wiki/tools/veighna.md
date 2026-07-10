---
title: "VeighNa 量化平台"
tags: [tool, platform, vnpy, backtesting, CTA]
source_count: 5
---

# VeighNa / vnpy

VeighNa（原名 vnpy）是上海韦纳软件科技开发的 Python 量化交易平台，覆盖 CTA、多因子、算法交易等。

## 核心组件
- **VeighNa Studio**：一键安装的 Python 环境，包含 [[VeighNa Trader]]。
- **vnpy_ctastrategy**：CTA 策略模块，提供 `CtaTemplate` 和事件驱动回测。
- **vnpy.alpha**：多因子投研模块，数据、模型、策略一体化。
- **DataManager**：数据导入管理。
- **CtaBacktester**：CTA 回测界面。
- **BacktestingEngine**：事件驱动回测引擎。

## 关键辅助类
- `BarGenerator`：Tick/1分钟 K 线合成任意周期 K 线。
- `ArrayManager`：缓存固定长度 K 线数据并快速计算常用指标。

## 安装
- Windows 推荐使用 VeighNa Studio 安装包。
- Python 环境注意不要使用中文路径。

## 工作流集成
- 支持 CLI vn-tools（data_fetch, backtest_run, backtest_optimize 等）。
- 可作为 Harness 的一部分，由 Agent 调用。

## 社区
- 公众号：vnpy-community，提供教程和经验分享。

## 相关链接
- [[VeighNa Studio]]
- [[veighna-trader]]
- [[vnpy.alpha]]
- [[CTA 策略]]
- [[事件驱动回测]]
- [[BarGenerator]]
- [[ArrayManager]]
- 所有课程均涉及 VeighNa