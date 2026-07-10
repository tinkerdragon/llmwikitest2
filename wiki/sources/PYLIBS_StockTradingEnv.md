---
tags: [source, python, reinforcement-learning, gym, trading-environment]
date: 2026-07-24
source_count: 1
---
# Stock Trading Environment (OpenAI Gym)

Source: `raw/school/PYLIBS/StockTradingEnv.py`  

A custom [[OpenAI Gym]] environment for stock trading. Action space: Hold=0, Buy=1, Sell=2. Observation is the current row of a DataFrame. Reward is change in portfolio value. Handles invalid buy/sell with large negative reward.

## Related
- [[OpenAI Gym]]
- [[Reinforcement Learning]]
