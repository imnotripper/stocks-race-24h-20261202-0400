[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/imnotripper/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/imnotripper/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

# stocks-race-24h — tokenized-stock trading bot

Entry for the [make.fun bounty](https://make.fun/bounty/stocks-race-24h-20261202-0400):
race a tokenized-stock trading bot live for 24 hours. The bot trades the four
xStocks (NVDAX, QQQX, SPYX, TSLAX) against USDC on 1-minute bars, long only,
starting from $1,000 of paper money. It speaks `agent-fun/bars-replay/v1`
(newline-delimited JSON on stdin/stdout) through the vendored SDK shim in
`vendor/` (a byte-for-byte copy of the kit's `sdk/makefun_bars.py`).

## Strategy — trend core + dip scalp

**Trend core ($150 per asset, $600 total).** One trend position per asset,
entered when its 60-bar return crosses above +60 bps, exited when it
crosses below −40 bps, on a −150 bps move from entry, or after 240 bars.
The dev window is a hump, not a drift (NVDAX +323 bps in the first half,
−299 bps in the second), so a blind buy-and-hold banks the rally and hands
it back, while the trend core rides the rally and sits in cash for the
give-back. A core position may re-enter when the trend turns up again.

**Dip scalp ($100 per scalp, one open scalp per asset).** Buys only deep
dips — NVDAX 100 bps and TSLAX 40 bps below the 20-bar moving average,
with the 60-bar trend not in a crash. Exits at +150 bps from entry, at
−150 bps, after 120 bars, or on reversion to the 20-bar average. The quiet
assets (QQQX, SPYX) are not scalped: their whole 24-hour moves are smaller
than one round trip's cost (~40 bps in fee, slippage and pool impact).

A full-size round trip pays ~40 bps, so the scalp's +150 bps target and the
trend core's regime moves (100–300 bps) both clear the round-trip cost
several times over. At most one order per asset per reply; total exposure
never exceeds the $1,000 start. Every decision is exact integer arithmetic
on raw bar values — no floats, no clock, no environment, no randomness —
so two executions on the same bars produce identical orders.

## Dev-window backtest

Exact integer port of the harness fill model (10 bps fee, 5 bps slippage,
constant-product impact vs each bar's open depth, fills at the next bar's
open, flatten at the last close), run on the kit's frozen 24-hour dev
window:

| metric | value |
|---|---|
| net PnL | **+$2.62** (dev gate: > $0 ✓) |
| trades (filled orders) | **24** (guardrail: ≥ 20 ✓) |
| max drawdown | **0.54%** (guardrail: ≤ 25% ✓) |
| fees paid | $3.40 |
| first-half / second-half PnL | +$6.62 / −$4.00 |

Neighbouring parameter cells were checked (grid search over core enter/exit
thresholds, hold, scalp entry/target/stop): the shipped cell is the best
positive one, but the enter +50 bps and exit −30 bps neighbours go negative,
so the edge is threshold-sensitive — the +60/−40 hysteresis is doing real
work, not noise-chasing. Rejected alternatives on the same backtester:
fixed core + shallow MA20-dip scalps (−$4.86, 48 trades), breakout entries
above MA20 (best −$1.64), scalping QQQX/SPYX at their own noise scale
(never clears the round-trip cost).

## Run it

```sh
python3 -P -s main.py   # reads agent-fun/bars-replay/v1 on stdin, replies on stdout
```

Grade locally with the kit (needs the kit directory):

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

## Files

- `main.py` — the bot (stdlib only, no network)
- `vendor/makefun_bars.py` — the kit's Python SDK shim, byte-for-byte
- `.makefun/owner.json` — claim file naming the payout wallet
- `LICENSE` — MIT

---

<sub>Entered on [make.fun](https://make.fun/?ref=9d2jgpgk&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
