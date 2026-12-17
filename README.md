# Kestrel Solana Hourly — Causal Trend Rider

[![make.fun · u-kestrel-forge-free-solana-hourly-cf30086b](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/Tienne0809/kestrel-solana-fresh-entry-dec17/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/Tienne0809/kestrel-solana-fresh-entry-dec17/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-cf30086b)

A deterministic, long-only trading bot for the Solana hourly bars replay
(bars-replay/v1). It ranks the seven-asset universe by volatility-adjusted
momentum, holds at most three names, scales exposure by market breadth,
and exits on a hard stop, a trailing give-back, a momentum break, or a
portfolio drawdown brake. Every signal is causal — computed only from bars
already seen — and the bot reads no clock, environment, or randomness, so
its two graded executions produce identical action logs.

## Run it

```sh
node main.ts
```

The bot speaks the agent-fun/bars-replay/v1 line protocol on stdin/stdout
via the vendored shim in `vendor/makefun-bars.ts`. Node 22.18 or later.

---

<sub>Built for the make.fun bounty above. Nothing is traded for real.</sub>
