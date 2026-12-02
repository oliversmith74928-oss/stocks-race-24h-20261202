# Stocks Race 24h — Equal-Weight Rebalancing Bot

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/oliversmith74928-oss/stocks-race-24h-20261202/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/oliversmith74928-oss/stocks-race-24h-20261202/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A trading bot for the make.fun bounty **Race a tokenized stock trading bot live for 24 hours**
(`stocks-race-24h-20261202-0400`). It trades the four xStocks NVDAX, QQQX, SPYX and TSLAX
against USDC on 1-minute on-chain bars, starting with $1,000 of paper money, long only.

## Strategy

Equal-weight buy-and-hold core with per-bar rebalancing. The dev window is nearly flat:
every actively-trading house baseline loses money to the ~42 bps round-trip cost (fees,
slippage and pool price impact), while buy-and-hold makes a small profit. So the bot:

- **Core**: on the first tradable batch it spends its whole $1,000 in four equal slices,
  $250 per symbol, and holds them to the end of the window.
- **Rebalancing**: on every bar it pulls each symbol back toward its 25% target weight.
  Whenever a symbol has drifted at least $1.01 from target it sells the excess or buys
  the shortfall. Each rebalance trade is tiny (a few dollars), so its fee is pennies,
  but it harvests the minute-scale mean reversion of the pools — selling a symbol that
  just popped, buying one that just dipped — while keeping the book at equal weight.
- **Costs**: orders carry `max_slippage_bps` of 200 (one-minute moves in the dev window
  never exceeded ~80 bps). Buys are sized from the cash on hand, since a reply's sells
  never fund its buys; sells are sized in raw token units from the latest close.

## Determinism

Every decision is a pure function of the `hello`, the batches and the account the
harness sends: no wall clock, no randomness, no network, no files, no environment
reads. Two runs on the same data produce byte-identical action logs.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, run as `node /bot/main.ts`).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's `sdk/makefun-bars.ts` shim
  for the agent-fun/bars-replay/v1 protocol.
- `LICENSE` — MIT.
