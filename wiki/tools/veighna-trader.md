---
title: "VeighNa Trader"
tags: [tool, platform, veighna]
source_count: 3
---

# VeighNa Trader

VeighNa 的图形化主界面，用于策略开发、回测和实盘管理。

## 主要功能
- 启动后加载 CTA 策略模块（CtaStrategy）。
- 通过 `CtaBacktester` 进行历史回测。
- 支持参数优化（Optuna 或暴力搜索）。
- 实盘交易通过加载 Gateway 接口连接券商。

## 使用流程
1. 安装 VeighNa Studio。
2. 启动 VeighNa Trader，加载 DataManager 导入数据。
3. 将策略 .py 文件放入 `strategies` 目录。
4. 在 CtaBacktester 中加载策略，设置回测参数，运行回测。
5. 通过绩效图表分析结果。

## 相关链接
- [[VeighNa]]
- [[课程3：CTA 时序策略投研]]
- [[CTA 策略]]