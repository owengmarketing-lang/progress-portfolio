# Futures Trading System (MNQ)

**Started learning to trade:** February 2026
**Started building this system:** Late September 2026
**Time spent:** About 14–16 hours a week
**Status:** Practice and backtesting only, no real money yet. A pre-registered test on 2026 data is running now.

> **All results on this page are simulated.** They come from backtests and replay practice on historical market data, not live trading.

## What I trade

MNQ: Micro E-mini Nasdaq-100 futures, traded on the CME.

## The approach

I trade the 9:30 a.m. New York open. The setup is a "Judas swing": price makes a fake-out move at the open, and I enter in the other direction. Every trade follows fixed written rules with a 1R stop. I keep the exact entry rules private.

**What "R" means:** R is the amount risked on a trade. A result of +0.10R per trade means that, on average, each trade made one-tenth of what it risked.

## How I test

- **Replay practice:** I trade real historical minute and second data candle by candle, so I can't see what comes next, and log every trade in a journal.
- **Pre-registration:** before each test starts, I write down the rules and freeze them, so I can't adjust the rules to fit the results after seeing them.
- **Two fill assumptions:** I score trades two ways, counting a fill when price just touches my entry and only when it trades 1 tick through it.

## Tools I built

- **Replay trading desks** (built with Claude) with a trade journal, automatic scoring and a prop-firm evaluation tracker
- **A market-data pipeline** for futures data from Databento
- **Monte Carlo simulations** of prop-firm evaluations
- **A TradingView indicator** that marks the previous day's high and low and sweeps of the opening range

I also use TradingView for charting.

## Research

- Over 60 written research notes covering stop placement, breakeven rules, time-of-day filters, entry filters and prop-firm rules

## Results so far (simulated)

Only finished tests are posted.

| Test | Data | Trades | Win rate | Average per trade |
|---|---|---|---|---|
| Test 1 | Feb–May 2023 | 65 | 41% on touch / 43% at 1 tick through | +0.06R on touch / +0.10R at 1 tick through |
| Test 2 | May–Aug 2023 | 53 | 43% | +0.14R |
| All practice trades (Tests 1 and 2 plus a build period on 2024–2026 data) | 2023–2026 | 281 | — | +0.11R |

Looking back over all 281 trades, entries taken by 10:05 a.m. averaged **+0.22R** per trade. This came from reviewing past trades, so it isn't confirmed until a pre-registered test checks it.

## Current test

A pre-registered test on 2026 data is running. Its results will be posted here once it ends.

## Next steps

- [ ] Finish the pre-registered 2026 test
- [ ] If it confirms the strategy, take a prop firm evaluation (Tradeify Select 50K)
