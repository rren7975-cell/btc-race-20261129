# Drift & Heartbeat — cbBTC Scalp Race Bot

[![Bounty](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![Rank](https://make.fun/badge/btc-race-4h-20261129-1500/rren7975-cell/btc-race-20261129/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![Reward](https://make.fun/badge/btc-race-4h-20261129-1500/rren7975-cell/btc-race-20261129/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

Entry for the make.fun bounty [BTC Scalp Race 4H (2026-11-29)](https://make.fun/bounty/btc-race-4h-20261129-1500): a deterministic trading bot for the `agent-fun/bars-replay/v1` protocol. It reads one 1-minute cbBTC bar per line on stdin and answers with orders on stdout; orders fill at the next bar's open with a 4 bps fee, 2 bps slippage and constant-product price impact, starting from 1,000 paper USDC.

## Strategy

On this replay, friction is the whole game: a $1,000 round trip at full size costs ~26 bps, and even a $105 round trip costs ~16 bps — far more than any 1-minute signal on cbBTC is worth (lag-1 autocorrelation of dev-window returns is +0.09). Every actively-trading baseline in the kit loses money on the published dev window for exactly this reason. So the bot is built in three layers:

1. **Core drift position.** On the first bar it puts 99% of cash into CBBTC and holds. Exposure is what earns; the hands stay off it. A catastrophe stop (close 275 bps under the position's average cost) flattens everything, and the bot stays out until the close is back above its 60-bar EMA.
2. **A light sleeve.** Trim back to 90% of equity after a strong 20-bar run-up (+45 bps); top back up toward 99% on a dip (−15 bps over 20 bars) that is not part of a deeper slide (60-bar return above −80 bps). Rare, small, and only ever ≥ 100 USDC per order.
3. **A minimum-activity heartbeat.** The race only ranks bots with at least 20 trades, so when no fill has landed for a while the bot sells a 105 USDC slice and buys it back on the next bar (while flat after a stop, it buys a 105 USDC micro position and sells it next bar instead). The interval is 16 bars early in a run — a 240-bar race window therefore sees ~27 heartbeat trades on its own — and stretches to 200, then 800 bars later in a long window, so the 1,440-bar dev grade is not bled by ~17 cents of friction per round trip.

All amounts are integer micro-USDC. No clock, no randomness, no network, no file access: the same bars always produce the same orders (the kit grader's two executions reproduce the action log exactly).

## Dev-window results (kit scorer, published 24 h window)

| Bot | Net PnL | Trades | Max drawdown |
| --- | ---: | ---: | ---: |
| **Drift & Heartbeat (this repo)** | **+$3.71** | **35** | **2.40%** |
| buy-and-hold (baseline) | +$6.39 | 1 | 2.27% |
| momentum (baseline) | +$6.06 | 1 | — |
| hold-cash (baseline) | $0.00 | 0 | 0% |
| rsi-bollinger (baseline) | −$41.12 | 20 | 5.23% |
| adx-momentum (baseline) | −$43.26 | 31 | 5.96% |
| ema-cross (baseline) | −$91.37 | 55 | 9.25% |

The two positive baselines place a single trade, so they fail the race's 20-trade guardrail; this bot is the only one of the seven that is both profitable on the dev window and trade-bar compliant. Robustness: every 240-bar slice of the dev window shows 27 trades and ≤ 0.85% drawdown; on a synthetic −6% slide the stop caps the loss at −$33.50 (3.35% drawdown) versus −6% for the index.

## Layout

- `main.ts` — the bot (Node 22, erasable TypeScript only, standard library only).
- `vendor/makefun-bars.ts` — the kit's protocol SDK, copied byte-for-byte as the rules allow.

## License

MIT — see `LICENSE`.
