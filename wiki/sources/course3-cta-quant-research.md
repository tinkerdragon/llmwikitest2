---
title: "课程3：结合 Vibe Coding 掌握 CTA 时序策略投研"
date: 2026-07-10
tags: [course, CTA, event-driven-backtesting, VeighNa, strategy-optimization]
author: "陈晓优"
source: "raw/南方科大量化课程3_CTA量化投研.pdf"
---

# 课程3：结合 Vibe Coding 掌握 CTA 时序策略投研

- **讲师**：陈晓优
- **日期**：2026-07-10

## 摘要
从实践开始：导入历史数据、编写策略代码、运行历史回测、评估策略绩效、优化策略参数。

详细介绍 [[VeighNa Trader]] 的数据导入（DataManager）和策略文件放置（strategies 文件夹）。演示回测绩效评估的四张图表：账户净值、净值回撤、每日盈亏、盈亏分布。强调参数优化要点：避免资金曲线走平、避免异常段、选择斜率平稳的参数。

结合 Harness 展开学习：利用 Claude Code 和 Kilo Code，注入框架源码（vnpy / vnpy_ctastrategy）、示例策略、回测工具。强调“自己理解了才是关键”。

比较两种回测模式：向量化回测（速度快、精度低、易未来函数） vs 事件驱动回测（精度高、速度慢、杜绝未来函数）。阐述事件驱动原理：T 时刻收 K 线计算信号委托，T+1 时刻撮合。

重点讲解 CtaTemplate 的回测流程：回调函数（on_init/on_start/on_bar）和主动函数（send_order/cancel_order），以及 BarGenerator（K线合成）和 ArrayManager（K线缓存容器）两个辅助类。

扩展内容：多种均线（SMA、EMA、WMA、KAMA、DEMA、HMA、VWMA）、不同期货品种（黑色系、化工、能源、农产品）、多时间周期。总结人工回测的难点：代码重复、改均线繁琐、换品种麻烦、命令行重复、结果难对比、人工易错。建议用 AI Agent 辅助提效。

介绍回测绩效统计指标：年化收益率、最大回撤、收益回撤比、夏普比率等。讨论趋势跟踪信号（均线、震荡指标）与趋势突破信号（Donchian、Keltner、Boll 通道）。信号过滤增强（ATR、DMI、CCI、RSI）。出场逻辑：反向信号平仓、固定止盈止损、移动止损（傻瓜式跟踪）。动态仓位控制：基于 ATR 的反比例调整。

实战环节：申请 [[SimNow 模拟交易]]、策略每日生命周期、运维原则（盘中尽量不碰）、异常分类及推荐处置流程。

## 关键概念
- [[CTA 策略]]
- [[事件驱动回测]]
- [[双均线策略]]
- [[BarGenerator]]
- [[ArrayManager]]
- [[趋势跟踪信号]]
- [[移动止损]]
- [[动态仓位控制]]
- [[参数优化]]

## 工具/平台
- [[VeighNa Trader]]
- [[Claude Code]]
- [[Kilo Code]]
- [[SimNow 模拟交易]]

## 实践练习
- 导入历史数据并运行双均线策略回测
- 使用优化器寻找最佳参数
- 应用信号过滤和移动止损增强策略
- 申请 SimNow 仿真账号并尝试模拟交易