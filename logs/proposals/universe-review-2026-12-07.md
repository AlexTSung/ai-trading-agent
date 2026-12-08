# Core universe review — 2026-12-07

23 core names (4 speculative: MSTR, RKLB, ASTS, BBAI). Based on 11 research sessions and 21 Judge runs. **Suggestions only: nothing here has been changed.**

## Suggested cuts
- **NVDA**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **GOOGL**: downtrend: sell signal in 11 of the last 11 sessions; no winning trade yet (1 closed, -8.8% avg); dormant: no buy signal reached the Judge in 28 days
- **CEG**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **DT**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **GEV**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **NOW**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **HOOD**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **TWLO**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **MSTR** (speculative): downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **RKLB** (speculative): downtrend: sell signal in 10 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **ASTS** (speculative): downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **BBAI** (speculative): downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days

To act: `python3 universe_review.py cut SYMBOL "reason"`. This stops new buys only. An open position keeps its stop-loss and exit rules.

## Suggested additions
- None met the bar (2+ approval days, score >= 8.0, market cap >= $2B, no losing record).

## Core names

| Symbol | Days | Signal | vs MA50 | RSI | ATR% | Rev growth | Cap $B | Trades | Win% | Avg P&L | 7d Judge (appr/scored) | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AAPL | 33 | WEAK_BUY | +1.3% | 46 | 2.1 | +11.7% | 5,078.4 | 2 | 50 | +5.3% | 0/6 | ok |
| AMZN | 33 | STRONG_SELL | -0.3% | 48 | 3.9 | +12.1% | 2,760.2 | 0 | - | - | 0/6 | ok |
| ASTS* | 33 | STRONG_SELL | -31.9% | 46 | 10.3 | +187.1% | 10.8 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| BBAI* | 33 | STRONG_SELL | -19.3% | 49 | 9.4 | +31.5% | 0.9 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| CEG | 33 | STRONG_SELL | -7.7% | 36 | 5.0 | +45.4% | 85.5 | 2 | 100 | +4.7% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| COP | 33 | STRONG_SELL | -1.8% | 41 | 2.5 | +29.3% | 160.8 | 0 | - | - | 1/1 | downtrend: sell signal in 10 of the last 11 sessions |
| DT | 33 | STRONG_SELL | -10.5% | 65 | 4.4 | +17.4% | 13.9 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| GEV | 33 | STRONG_SELL | -15.1% | 46 | 6.6 | - | 193.5 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| GOOGL | 33 | STRONG_SELL | -7.3% | 52 | 4.0 | +24.7% | 3,537.6 | 1 | 0 | -8.8% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; no winning trade yet (1 closed, -8.8% avg); dormant: no buy signal reached the Judge in 28 days |
| HOOD | 33 | STRONG_SELL | -22.4% | 45 | 6.7 | +11.8% | 62.2 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| IBM | 33 | STRONG_BUY | +11.4% | 66 | 3.5 | +4.7% | 253.4 | 0 | - | - | 2/6 | ok |
| KDP | 33 | WEAK_BUY | +1.2% | 44 | 2.7 | +70.6% | 49.6 | 0 | - | - | 0/6 | ok |
| LLY | 33 | STRONG_BUY | +8.6% | 49 | 2.6 | - | 1,343.8 | 0 | - | - | 0/6 | ok |
| MRK | 33 | STRONG_SELL | -0.7% | 47 | 2.9 | +4.7% | 352.6 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| MSFT | 33 | STRONG_SELL | -11.0% | 23 | 3.5 | +18.8% | 3,405.4 | 3 | 33 | -2.0% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| MSTR* | 33 | STRONG_SELL | -47.7% | 24 | 12.1 | -2.5% | 27.7 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| NOW | 33 | STRONG_SELL | -29.3% | 20 | 5.4 | +20.5% | 86.7 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| NVDA | 33 | STRONG_SELL | -32.2% | 39 | 10.1 | +103.2% | 3,160.1 | 4 | 25 | -0.8% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| PFE | 33 | STRONG_SELL | -0.1% | 50 | 2.0 | -0.4% | 164.8 | 0 | - | - | 0/1 | downtrend: sell signal in 11 of the last 11 sessions |
| PYPL | 33 | WEAK_BUY | +1.7% | 47 | 3.0 | +2.0% | 48.0 | 1 | 100 | +4.0% | 0/6 | analyst consensus is negative (3 buy / 4 sell) |
| RKLB* | 33 | STRONG_SELL | -6.7% | 46 | 8.4 | +72.7% | 36.7 | 0 | - | - | 0/0 | downtrend: sell signal in 10 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| TGT | 33 | STRONG_BUY | +11.6% | 78 | 3.0 | +7.1% | 80.9 | 0 | - | - | 0/6 | ok |
| TWLO | 33 | STRONG_SELL | -22.0% | 38 | 5.0 | +19.9% | 28.2 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |

`*` = speculative sleeve. A new name is only flagged on a losing record until it has been in the core 21 days.
