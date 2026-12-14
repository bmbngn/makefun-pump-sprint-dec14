# Dip-bounce sprint bot: +1.01 SOL on the 403k-slot dev window, 42 round-tripped mints, 3.1% max drawdown — strict filters kept after relaxations tested worse

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![make.fun rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/bmbngn/makefun-pump-sprint-dec14/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![make.fun reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/bmbngn/makefun-pump-sprint-dec14/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)

A deterministic paper-trading bot for the pump.fun replay harness
(`agent-fun/replay/v2`), written as one self-contained Python file: 10 SOL of
paper capital, at most 5 open positions, orders capped at 1% of a curve's
real SOL reserve, 2-slot latency, and a minimum bar of round trips of at
least 0.01 SOL on at least 20 distinct mints with maximum drawdown at most
50%.

The core observation from the kit's dev window (128,058 events, 1,222 mints)
is that strength is a sell signal on pump.fun bonding curves: momentum, SOL
inflow and buy imbalance all predict negative forward returns, because the
arriving crowd is exit liquidity. So this bot buys the opposite setup, in
small size, and spends a separate tiny sleeve purely on clearing the
20-mint minimum bar inside a 6-hour window.

## How it trades

- **Main entries (rare, 17 per 403k slots in replay):** mint at least 2,000
  slots old, at least 3 SOL real reserve, at least 25 trades, price 30–70%
  below its all-time peak, creator not dumping (creator sells at most 35%
  of creator buys, none in the last 250 slots), top holder at most 45% of
  bought supply, and price stabilising at least 3% above its recent low.
- **Sizing:** target 6% of real reserve, capped at 1.4 SOL, built in
  tranches of at most 0.25 SOL and at most 0.9% of real reserve per reply,
  added at most every 15 slots while the dip persists. A mint is bought at
  most once in the whole run; re-entering exited mints was the most
  expensive mistake in backtests.
- **Exits:** +30% take profit on liquidation value vs fee-inclusive cost,
  −9% stop, 9-point trailing giveback after +16%, 1,600-slot time stop,
  immediate exit on a creator dump.
- **Guardrail sleeve:** 0.012 SOL dip buys on younger curves (age ≥ 200
  slots, real reserve ≥ 1.35 SOL, 5–85% below peak), held at most 170
  slots at +6%/−8%, pacing toward 25 distinct round-tripped mints over
  ~45,000 slots with a two-step filter-relaxation ladder if it falls
  behind pace, so the minimum bar clears even in a quiet window. It stops
  once its mint quota is met.

## Measured locally (own replay of the kit dev dataset)

2-slot latency, 125 bps curve fees, 0.000105 SOL per order:

- Full dev window (403k slots): **+1.01 SOL net, 42 distinct round-tripped
  mints, 3.1% maximum drawdown**, 71 buys / 42 sells, 1 rejected order.
- Six separate ~54k-slot (6-hour) slices: five lose 0.014–0.031 SOL
  (sleeve bleed, no main setup appeared) and one makes +0.24 SOL; every
  slice round-trips 23–26 mints, clearing the 20-mint bar.
- Relaxing the main filters to force more entries inside 6 hours (age
  2,000→600 slots, shallower dips, weaker rebound) made the full window
  go from +1.01 to as low as −1.20 SOL, so the strict filters stay: the
  profile is a small median loss with a right tail, by design.
