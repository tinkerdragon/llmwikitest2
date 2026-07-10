---
tags: [course, CTA, backtesting, trend-following]
date: 2026-07-12
source: "raw/南方科大量化课程3_CTA量化投研.pdf"
---

# 课程3：结合Vibe Coding掌握CTA时序策略投研

2026-07-10 陈晓优讲授。本课程从实践出发，带领学员完成CTA策略的完整投研流程，包括数据导入、策略编写、回测评估、参数优化，并深入讲解事件驱动回测原理和信号体系。

## 核心内容

### 1. CTA投研全流程
1. **准备投研环境**：安装[[VeighNa Studio]]，导入历史数据（CSV）。
2. **编写策略代码**：基于[[CtaTemplate]]开发，放置到strategies文件夹。
3. **运行历史回测**：使用CtaBacktester模块设置参数并运行。
4. **评估策略绩效**：查看账户净值、回撤、日盈亏、盈亏分布等四张图表；关注年化收益率、夏普比率等（见[[回测绩效指标]]）。
5. **优化策略参数**：选择参数范围，运行优化算法，选择避免近期走平、无明显异常段的稳定参数。

### 2. 事件驱动回测原理
- **向量化回测**：速度快但精度低，易出现未来函数。
- **事件驱动回测**（[[Event-Driven Backtesting]]）：精度高，杜绝未来函数。
  - T时刻：收到完整K线 → 计算指标信号 → 发送交易委托。
  - T+1时刻：委托撮合检查，严格事件顺序。
- 一套代码覆盖回测到实盘：CtaTemplate → BacktestingEngine（回测）/ StrategyEngine（实盘）。

### 3. 策略模板与核心类
- **参数与变量**：参数由外部指定（str/int/float/bool），变量由内部计算，需在列表声明。
- **回调函数**：`on_init`, `on_start`, `on_bar`, `on_stop` 接收数据推送。
- **主动函数**：`send_order`, `cancel_order` 发送指令。
- **辅助类**：
  - [[BarGenerator]]：K线合成器（tick→1分钟→任意周期）
  - [[ArrayManager]]：缓存K线，快速计算常用指标
- `on_bar`核心逻辑：全撤之前委托，更新am缓存，计算指标，判断多空信号，执行委托。

### 4. 信号与策略变体
- **均线种类**：SMA, EMA, WMA, KAMA, DEMA, HMA, VWMA
- **趋势跟踪类信号**：均线跟随、震荡指标（RSI, MACD）
- **趋势突破类信号**：Donchian, Keltner, Bollinger通道、形态突破
- **信号过滤增强**：ATR/STD波动率，DMI/CCI/RSI过滤器
- **出场逻辑**：反向信号、固定止盈止损、ATR倍数止损、移动止损（Chandelier）
- **动态仓位控制**：基于ATR的反比例调整，提高Sharpe，平滑曲线

### 5. 实盘准备与运维
- 申请[[SimNow]]仿真账号，配置7x24环境。
- 策略每日生命周期：夜盘开盘前启动，下午收盘后停止，分析当日成交。
- 运维原则：尽量不碰策略，迫不得已盘中不碰，使用回测一致的环境，降低不确定性。
- 异常处理流程：停止交易→全撤委托→确认状态→处置错误仓位→尝试恢复。

### 6. 结合Agent提效
- 提供策略代码和回测脚本让Agent全量阅读，先规划再执行。
- 解决重复劳动：代码复制、品种/周期手动修改、结果汇总对比等。

## 参见
- [[Event-Driven Backtesting]]
- [[CTA Strategy Development]]
- [[Trend Signals and Exits]]
- [[VeighNa Platform]]
