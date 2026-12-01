# makefun-btc-scalp-4h-20261201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Panmeii/makefun-btc-scalp-4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Panmeii/makefun-btc-scalp-4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A BTC scalping bot for make.fun's BTC scalp race on 1-minute bars: a sticky trend core (88% of equity, in only on a strong 60-bar move above its 50-bar EMA) plus a $105 mean-reversion slice that cycles around the 10-bar average and keeps the trade count above the race's 20-trade bar. It trades cbBTC/USDC on 1-minute bars with $1,000 of paper money, deterministic, standard library only, no network, no clock.

Backtested locally on the kit's frozen 24-hour dev window with the exact fill model (4 bps fee, 2 bps slippage, constant-product impact, fills at the next bar's open): net PnL **+$11.16** after every fee, 235 trades, max drawdown 1.21%. Across 41 sliding 4-hour windows it never makes fewer than 22 trades.

## Run it

```sh
node main.ts
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout: one JSON line per minute (hello, then a batch per bar, then done), one reply per batch.

---

<sub>Entered on [make.fun](https://make.fun/?ref=Panmeii&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
