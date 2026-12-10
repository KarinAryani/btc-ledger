# BTC Ledger — slow-trend keeper

[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/KarinAryani/btc-ledger/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/KarinAryani/btc-ledger/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

Karin Aryani's entry for make.fun's "BTC Ledger: Trade 3 Assets, Keep the
Most BTC" ($50, deadline Fri Dec 11 2026 19:00 WIB).

A bot that starts with 1 BTC of paper money and trades ETH, SOL and RAY
against BTC on 15-minute candles. It buys 30% of holdings only when a
6-hour average of the log price sits clearly above its 24-hour average,
and sells everything when that trend breaks or the price gives back 2.5%
from its best close since entry. See STRATEGY.md for the full reasoning
and the backtest numbers.

Practice window (Dec 1–4, 2026): score 1.0371 BTC, final 1.056 BTC,
worst drawdown 1.8%, 7 filled trades — against 0.6209 for the shipped
momentum baseline.

Run it: `node main.ts`, one JSON candle per line on stdin, one JSON
decision per line on stdout.
