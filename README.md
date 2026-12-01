# Dip & Drift

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Riel666/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Riel666/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A long-only cbBTC trading bot for the make.fun 24-hour BTC race on 1-minute bars (agent-fun/bars-replay/v1). It starts with 1,000 USDC of paper money and trades Coinbase Wrapped BTC against USDC, one closed 1-minute bar at a time, with every order filling at the next bar's open.

## Strategy

The dev window is a rising day (+2.83% close to close) with one sustained rally of about +1.9% inside an hour around bar 500 and sharp down-spikes scattered through it. Two repeatable edges show up in the window, and this bot trades both, one position at a time:

- **DIP (fade):** after a sharp 5-minute drop (−30 bps or worse) confirmed by a 15-minute drop (−10 bps or worse), the price bounces about +50–80 bps over the next hour on average. The bot buys the dip and banks a modest bounce, or gives up quickly if the slide is real.
- **DRIFT (trend):** when the 60-minute return is +50 bps or better and the last 5 minutes are not falling, the move tends to keep going for a while. The bot buys the drift and rides it with a wide trailing stop, instead of selling the first small gain.

- **Entry, flat only:** whichever signal fires first, one 300 USDC slice. The trend signal is checked first; the order is fixed so the bot is deterministic.
- **Exit, per mode:** DIP exits at +120 bps, or after 60 bars, or −100 bps off the peak since entry; DRIFT exits at +300 bps, or after 300 bars, or −100 bps off the peak. Either mode also exits on a hard stop of −120 bps from the entry close, so a position that gaps against the bot never sits through the whole window.
- **End of window:** no new entry in the last 120 bars, and any open position is flattened from bar 1320 on, so nothing is left to the forced sale at the last close after a late drop.

The bot never trades during warm-up, never reads the clock, and never uses randomness: every decision is a pure function of the closes so far, so two runs on the same data answer byte for byte the same.

## Results

The kit's own grader, run locally twice (grade-local, process driver): **net PnL +13.156713 USDC on 16 trades, max drawdown 0.40%, win rate 0.75**, guardrails met, both executions reproduced byte for byte. Fees $1.93; at 2x fees the net is still +$11.23. The same rules, untouched, are also positive on three earlier windows (+$4.93 on the 23 Nov 24h window, +$7.52 on the 30 Nov 24h window, +$0.98 on the 29 Nov 4h window).

## Run it

```sh
node main.ts
```

The grader runs `node /bot/main.ts` (Node 22, type stripping, standard library only). The bot speaks agent-fun/bars-replay/v1 over stdin/stdout: one `hello`, one `batch` per minute, one `reply` per batch. `vendor/makefun-bars.ts` is a byte-identical copy of the kit's SDK shim.

## License

MIT — see LICENSE.

---

<sub>Entered on [make.fun](https://make.fun/?ref=nrw7bbqr&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
