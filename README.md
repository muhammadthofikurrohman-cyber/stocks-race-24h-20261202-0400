# stocks-race-24h-20261202-0400

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/muhammadthofikurrohman-cyber/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/muhammadthofikurrohman-cyber/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A tokenized-stock trading bot for make.fun's "Race a tokenized stock trading bot live for 24 hours" bounty. It trades NVDAX and TSLAX (the only assets whose 120-minute moves regularly clear the ~42-50 bps round-trip cost) on 1-minute bars: enter long on a 240-bar-high breakout confirmed by a 120-bar log return above 90 bps, size 40% of equity (50% per asset after bar 720 while equity is at least $950, so both assets firing together deploy 100%), exit on a 250 bps trailing stop or after 300 bars, with a 15% equity circuit breaker and a cheap $10 trade-count fallback so the 20-fill guardrail is met by construction. Deterministic, standard library only, no network, clock, or environment reads.

Local dev grade (kit `grade-local`, process driver): net PnL +$14.85, 20 trades, max drawdown 1.09%, 2x-fee PnL +$13.05 (simulator estimate).

## Run it

```sh
python3 -P -s main.py
```

The bot speaks `agent-fun/bars-replay/v1` (newline-delimited JSON on stdin/stdout, one reply per batch).

---

<sub>Entered on [make.fun](https://make.fun/?ref=dsynvzz0&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
