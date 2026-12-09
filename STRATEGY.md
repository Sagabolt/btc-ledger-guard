# BTC Ledger — Guarded Basket

## How the bot decides

The bot buys an equal-weight basket of ETH, SOL and RAY — 33% of total
holdings each — on the first candle it sees for each asset, and then
holds it for the rest of the window unless the broad basket breaks down.
It sells everything (100% of each position) when either of these fires:

1. **Basket trailing stop:** the equal-weight alt index (mean of the three
   assets' log closes, updated on every line) falls 3% below its peak.
2. **Basket momentum exit:** the index's momentum over its last 32 entries
   (about 10.7 steps) falls below −2%.

Otherwise it never trades again. No new entries are ever made after the
first three buys, and no position is ever re-entered after an exit.

## Why this shape

The score is final BTC × (1 − worst drawdown), so a trade has to earn
more than its 0.3% fee twice over (in and out) *and* not deepen the
drawdown. The house momentum baseline churns 440 trades on the practice
window and scores 0.621 BTC — fees alone eat 0.23 BTC. A plain
buy-and-hold basket scores 1.054 on the same window but is defenceless:
mirroring the window (alts −9% instead of +9%) drops it to 0.821.

The guard keeps the upside and caps the downside. On the practice
window (Dec 1–4, 2026) it scores **1.0544 BTC** (final 1.0809 BTC,
worst drawdown 2.45%, 3 trades, 0 rejected) — identical to buy-and-hold,
because the guard never fires there. On the mirrored window it scores
**0.951** instead of 0.821, and across 12 block-bootstrap windows its
mean is 0.947 with a worst of 0.915, against 0.923 / 0.885 for
buy-and-hold. The guard is deliberately wide (3% / −2%): tighter stops
fire on 15-minute noise and throw away the move they were meant to
protect, which the search verified (a 1.5% stop scores 0.960 on the
practice window).

The bot never sees its balance or fills, so it keeps its own exact
ledger mirroring the replay: pending orders fill at the next candle's
open for that asset (or are dropped if that candle never comes), buys
are refused when the BTC balance cannot cover them, and sells are
capped at the position held. All money is `BigInt` (pBTC); floats touch
only signal ratios (log closes), never amounts. No randomness, no clock,
no network, no imports — two runs answer every line alike (verified:
the kit's `grade-local` regrade reproduces byte for byte).

## Practice-window result (kit `grade-local`, process driver)

```
score     1054375555056 pBTC  (final BTC x (1 - worst drawdown))
final BTC 1080864236575 pBTC, worst drawdown 24506 millionths
trading   3 trades (ETH 1, SOL 1, RAY 1), 0 of 864 decisions rejected
```

House momentum baseline on the same window: score 0.6209 BTC,
final 0.7880 BTC, drawdown 21.20%, 440 trades.

## Run it

```sh
node main.ts
```

Reads candle lines on stdin, writes one decision per line on stdout,
exits on EOF. Node 22+ (the grader runs Node 22.23.4).
