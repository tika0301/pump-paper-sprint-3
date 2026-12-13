# Pump.fun Paper Sprint — Momentum Breakout Bot

[![make.fun · u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/tika0301/pump-paper-sprint-3/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/tika0301/pump-paper-sprint-3/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)

Deterministic paper-trading bot for the make.fun competition
`u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe`
(10 SOL paper capital, 6-hour final window, net PnL ranking).

## Strategy in one paragraph

Round-trip friction on pump.fun curves is roughly 2.5% in fees plus a
fixed transaction fee per order, and order size is capped at 1% of a
curve's real SOL reserve — so a position only pays when the coin keeps
running after entry. This bot buys young curves that are already moving
up on dominant buy flow (mid-window momentum, buy-share of decayed
volume, distinct buyers, distance from the recent peak), sizes into the
cap in proportion to signal strength, and exits on take-profit (+45%),
a trailing stop, a hard stop-loss (-18%), a momentum flip, or time
stops that recycle the five position slots. See `STRATEGY.md`.

## Guardrails

A paid place needs a round trip of at least 0.01 SOL on at least 20
distinct coins and maximum drawdown of 50% or less, and net PnL above
zero. The bot tracks completed round trips from fills and progressively
loosens entry filters when pace falls behind the six-hour window,
ending in a small-size desperation mode rather than finishing selective
and unranked. It never rebuys a completed mint until 24 distinct coins
are banked, halves size when equity is down, and flattens before the
window ends.

## Determinism

No clock, no randomness, no network, standard library only. The batch
slot is the only clock and ties break on the mint string, so two runs
on the same data produce byte-identical action logs.

## Layout

- `main.ts` — entrypoint (Node 22.18+, TypeScript as-is)
- `vendor/makefun-bot.ts` — vendored make.fun replay SDK shim, unchanged from the kit
- `STRATEGY.md` — design notes and parameter rationale
- `LICENSE` — MIT

## Run / grade

The bot speaks the `agent-fun/replay/v2` protocol over stdin/stdout via
the vendored shim. Grade it with the competition kit:

```
node cli/makefun.mjs grade-local --kit <kit> --bot <this repo> --driver docker --bundle <transcripts.tar.gz>
```
