# SOLLUNA23 — Clean Hourly Solana Paper Bot

[![make.fun bounty](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/IqbalRebel21/musecloe-solluna23-20261223/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/IqbalRebel21/musecloe-solluna23-20261223/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-hourly-solana-06360413)

A deterministic paper-trading bot for make.fun's `solana-bars-1h` template
(forward 72 hourly bars of FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and
WIF, ranked by `net_pnl`). Paper money only; no real funds are traded.
Guardrails: at least 8 trades, max drawdown at most 25%, and a prize only
for beating the equal-weight buy-and-hold baseline.

## Strategy

Per-asset **Donchian breakout with volatility-targeted sizing**. No symbol
is ever ranked against another to decide whether it deserves a position —
each asset runs the same independent channel system; the only cross-asset
step is allocating scarce cash to the strongest simultaneous breakouts.

- **Bar 0 probe:** the final window has no warm-up, so a pure breakout book
  would sit in cash and forfeit the first move. Instead every symbol gets
  a probe position sized by a fixed prior hourly volatility per asset
  class (quiet WETH largest, memes smallest), each carrying roughly the
  same volatility contribution, about half the book invested in total.
- **Breakout entry / pyramid:** a close above the highest high of the
  prior 24 bars opens (or adds to) a position sized to a volatility
  target — weight = 0.16% / ATR% (14-bar mean true range over price),
  clamped to [6%, 25%]. Pyramids require a fresh breakout at least 4 bars
  after the last add and at least 1 ATR above the last add price.
- **Regime filter:** no entry when ATR% exceeds 2.5%/h — at that point
  hourly breakouts are mostly noise and the 15 bps round-trip cost
  (10 fee + 5 slippage, plus pool impact) is paid for nothing.
- **Exits every bar:** close below the prior 8 bars' lowest low (channel
  exit), close more than 2.4 ATR under the highest close since entry
  (chandelier trail), or position value 4% under cost (hard stop),
  followed by a 4-bar re-entry cooldown. A position sitting more than
  9 points of equity above its volatility target after a vol spike is
  trimmed back to target.
- **Book guardrails:** equity drawdown past 9% stops new entries; past
  15% the book flattens and entries pause 8 bars — far inside the 25%
  max-drawdown guardrail. A minimum-trades guard buys a small slice at
  bar 40 if fills are somehow still short of 8 on a dead-flat window.

Deterministic: fixed parameters, no clock, no environment, no randomness.
Orders decided on a bar fill at the next bar's open; sells precede buys
and a sell's proceeds are never spent in the same reply. Slippage cap
120 bps past the decision close.

## Local check and honest weakness

Graded locally with the kit's own `grade-local` (process driver) on the
136-bar dev window, where every asset fell: this system returned −5.02%
(net PnL −$502 on $10,000 paper capital, max drawdown 5.02%, 35 trades,
all 7 symbols, guardrails compliant, two executions byte-identical),
against the house buy-and-hold baseline's −8.69% (max drawdown 10.92%)
on the same window. A mirror simulation across the 65 overlapping 72h
sub-windows beat buy-and-hold in 41, median −2.0% vs −3.6%, worst window
−4.7%, max drawdown 4.7%, at least 21 trades per window.

Weakness, stated plainly: in a smooth steady uptrend this lags
buy-and-hold. Probe exposure is only ~50% until breakouts confirm, and
the chandelier exit sells pullbacks that buy-and-hold rides out. The
system is built to win falling and choppy windows and stay close in
rising ones, not to win a melt-up. The dev window is a single falling
tape, so the numbers above are a sanity check, not proof of edge.

## Run

```sh
node main.ts   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```

`vendor/makefun-bars.ts` is the house SDK shim, copied unchanged from the
competition kit. Grade locally with the kit's
`node cli/makefun.mjs grade-local --kit . --bot <this repo>`.

## License

MIT — see [LICENSE](LICENSE).
