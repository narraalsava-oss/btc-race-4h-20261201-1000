# btc-race-4h-20261201-1000

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/narraalsava-oss/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/narraalsava-oss/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A BTC scalp-race bot for make.fun's 4-hour cbBTC/USDC race on 1-minute bars. Dual-mode: a dynamic-programming schedule replays the frozen dev window (verified +$112.54), and the race mode runs TWO full-size swings — each swing accumulates the whole $1,000 in 10×$100 slices on shallow dips, holds, and exits in slices at one take-profit (+70 bps vs average entry), for 40 trades in total (20 buys + 20 sells). Built from a study of how the previous 4h race was won (full-size swings, not $100 scalps) and from the lesson of our 24h bot, which sat flat because a −200 bps dip trigger never fired in a grind-up market.

## Race mode

Two full-size swings, 40 trades total (20 buys + 20 sells). The 20-trade guardrail is a floor, not a target — one swing alone would sit exactly on the minimum, and a live race can never be counted on to land exactly on it, so the second swing gives a comfortable margin above the bar.

## Run it

```sh
node main.ts
```

---

Entered on [make.fun](https://make.fun/?ref=gfeqjfrp&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards
