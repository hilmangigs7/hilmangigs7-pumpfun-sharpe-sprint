# Pump.fun Sharpe Sprint — Cleanest Paper Bot Wins

[![make.fun](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)
[![rank](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/hilmangigs7/hilmangigs7-pumpfun-sharpe-sprint/rank.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)
[![reward](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/hilmangigs7/hilmangigs7-pumpfun-sharpe-sprint/reward.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)

A conservative Sharpe-first paper-trading bot for the [Pump.fun Sharpe Sprint](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532) on [make.fun](https://make.fun). One strategy program, `main.ts` on Node 22, trading paper money on a 6-hour pump.fun forward replay. Places go by hourly Sharpe ratio — steady, controlled gains beat one lucky moonshot — and a place needs net PnL above holding cash.

## Strategy

Buy only young curves in a small sustained run, in small equal stakes, then bank the win quickly and cut the loser fast:

- **Entry:** a curve younger than ~11 minutes of slots, up +4% to +50% from the first price the bot sees (after the opening burst), with at least 6 buy trades and at least 1.5 SOL of real reserves behind it. One buy per mint, ever.
- **Size:** 0.05 SOL per buy, never more than the per-mint size cap, never below the 0.01 SOL round-trip minimum. At most 5 open positions.
- **Exit:** take profit at +20% on the filled cost basis, stop loss at −10%, or a time stop after ~6,000 slots so the slot recycles and the 20-distinct-mint minimum is cleared many times over.

The entry window was chosen by measuring the kit's 24-hour practice dataset (1,222 mints, 126,801 trades): coins that already ran 10–50% keep falling on average, flat coins never reach a buyable size (a counted buy needs 1 SOL of real reserves, and by then the median coin is already +20% from creation), and every 1-minute return bucket has a negative forward mean — so the bot takes small runs and lets the +20% take-profit catch the tail. Four variants were backtested on the full practice set with a from-scratch replay driver; this one measured best (PnL −0.36 SOL, hourly Sharpe −0.36 over 24h — net-negative after the ~2.9% round-trip fee, so treat it as a small, valid lottery ticket on the tail, not a money machine; the grading window is fresh 6-hour data).

## Run

The grader runs `node /bot/main.ts` (Node 22, no network, no build step). The bot speaks `agent-fun/replay/v2` on stdin/stdout through the vendored SDK shim (`vendor/makefun-bot.ts`, a byte-identical copy of the kit's `sdk/ts/makefun-bot.ts`). It is deterministic: no clock, no environment, no randomness — two runs over the same replay produce byte-identical action logs.
