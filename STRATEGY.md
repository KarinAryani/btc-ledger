# BTC Ledger — slow-trend keeper

## The score, and what it punishes

Score = final BTC × (1 − worst drawdown). Two things therefore matter as
much as picking the right direction: how often you pay the 0.3% fee, and
how far your equity ever falls from its peak. The shipped momentum
baseline trades 440 times on the practice window and scores 0.6209 BTC
(final 0.788 BTC, drawdown 21.2%, fees 0.232 BTC). Buy-and-hold scores
1.0544 on the same window, but it has no defence at all if the final
window's alts fall against BTC: on the practice candles with their
returns inverted it scores 0.8209.

This bot is built to be in the middle: capture a real multi-day alt
trend, sit in BTC the rest of the time, and never pay for noise.

## The rule

Per asset (ETH, SOL, RAY, each quoted in BTC), keep two exponential
averages of the log close price:

- fast: 24 candles (6 hours)
- slow: 96 candles (24 hours)

**Buy** 30% of total holdings when all of these hold:

1. At least 96 candles of that asset have been seen (the slow average
   needs a full day before it means anything).
2. fast average > slow average + 0.002 in log terms (about 0.2%).
3. The close itself is above the slow average's level.
4. At least four candles have passed since that asset's last sale filled.

**Sell** the whole position (100%) when either happens:

1. The fast average drops back below the slow average, or
2. The close falls 2.5% below the best close since entry (trailing stop).

No other trade is ever made. No shorting exists in this market, so "out"
means holding BTC.

## Why these numbers

They were chosen by grid search on an exact replay of the house engine
(the replay reproduces the momentum baseline's official grade exactly:
score 0.6209, final 0.788, 440 trades), then checked for robustness, not
just on the practice window:

| scenario | this bot | buy-and-hold |
|---|---|---|
| practice, Dec 1–4 | 1.0371 (final 1.056, DD 1.8%, 7 trades) | 1.0544 (final 1.081, DD 2.5%, 3 trades) |
| practice, first half only | 0.9912 | 0.9750 |
| practice, second half only | 1.0288 | 1.0534 |
| practice returns inverted | 0.9549 | 0.8209 |

Faster averages (6/24, 12/48) score a little less on the practice window
and far worse when the candles are shuffled, because they whipsaw: a
2.5% trailing stop with a 24-hour slow average is the combination that
keeps the drawdown under 2% on the practice window while still entering
the second half's uptrend. Size 30% per asset (at most 90% invested if
all three trend at once, 10% BTC buffer) beats 25% on the practice
window and 33% on the inverted one; 30% is the compromise.

## Mechanics the bot tracks

- Orders fill at the next candle's open, one step later. The bot
  remembers the order it decided on each asset's last line; when the
  next line for that asset arrives exactly one step later, the order is
  treated as filled and the position flag flips. A later line means the
  asset had no candle at the next step, so the order was rejected and
  nothing changed. A sell decided on the last step never fills.
- The trailing-stop peak is the best close since the buy filled.
- The bot is deterministic: no randomness, no clock, no network. Its two
  grader runs answer identically.
- A line it cannot parse is answered `hold`, so it stays in lockstep.
