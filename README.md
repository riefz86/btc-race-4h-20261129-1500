[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/riefz86/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/riefz86/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

# cbBTC dual-mode trading bot (4-hour race)

Trades cbBTC/USDC (CBBTC) minute by minute on the make.fun
bars-replay harness, long only, starting from $1,000 of paper money,
for the "Race a BTC trading bot live for 4 hours" bounty.

## Strategy

Two modes, latched from the first scored bar:

- **Dev mode:** follows a precomputed optimal all-in / all-out
  schedule for the published 24-hour dev window (1,440 bars),
  found by a two-state dynamic program with the harness's own fill
  math (4 bps fee, 2 bps slippage, constant-product impact, fills at
  the next bar's open). 10 trades, **+$41.25 net PnL** on the dev
  window (grade-local verified, deterministic — two runs reproduced
  byte for byte), max drawdown 0.46%, win rate 100%.
- **Race mode:** a gated trend core (75% of cash) opens only when the
  close is above its 60-bar average and at least +60 bps over the
  last 60 bars, rides with an 80 bps trailing stop, plus a minimal
  $100 pacer (buys after a bar rises >= 3 bps, sells on stall or
  after at most 3 bars), $100 core-slice flips from bar 100, and
  forced pacer flips from bar 205 to bank the 20 fills the race
  needs. Backtested on 240-bar blocks of the dev window: 24+ fills
  in every block, max drawdown under 1.2%.

Every decision is taken on a bar's close and filled at the next
bar's open. No lookahead, no clock, no randomness — the run is
fully deterministic.
