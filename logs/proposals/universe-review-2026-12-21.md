# Core universe review — 2026-12-21

23 core names (4 speculative: MSTR, RKLB, ASTS, BBAI). Based on 11 research sessions and 21 Judge runs. **Suggestions only: nothing here has been changed.**

## Suggested cuts
- **NVDA**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **GOOGL**: downtrend: sell signal in 11 of the last 11 sessions; no winning trade yet (1 closed, -8.8% avg); dormant: no buy signal reached the Judge in 28 days
- **CEG**: downtrend: sell signal in 8 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **PYPL**: downtrend: sell signal in 9 of the last 11 sessions; analyst consensus is negative (3 buy / 4 sell)
- **DT**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **MRK**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **GEV**: downtrend: sell signal in 9 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **NOW**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **HOOD**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **TWLO**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **MSTR** (speculative): downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **RKLB** (speculative): downtrend: sell signal in 8 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **ASTS** (speculative): downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **BBAI** (speculative): downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days

To act: `python3 universe_review.py cut SYMBOL "reason"`. This stops new buys only. An open position keeps its stop-loss and exit rules.

## Suggested additions
- None met the bar (2+ approval days, score >= 8.0, market cap >= $2B, no losing record).

## Core names

| Symbol | Days | Signal | vs MA50 | RSI | ATR% | Rev growth | Cap $B | Trades | Win% | Avg P&L | 7d Judge (appr/scored) | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AAPL | 47 | STRONG_SELL | -1.1% | 42 | 2.0 | +11.7% | 4,970.1 | 2 | 50 | +5.3% | 0/3 | downtrend: sell signal in 8 of the last 11 sessions |
| AMZN | 47 | HOLD | +5.0% | 57 | 2.5 | +12.1% | 2,915.4 | 0 | - | - | 0/0 | ok |
| ASTS* | 47 | STRONG_SELL | -0.3% | 59 | 7.7 | +187.1% | 13.2 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| BBAI* | 47 | STRONG_SELL | -10.6% | 37 | 7.0 | +31.5% | 0.9 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| CEG | 47 | HOLD | +8.7% | 63 | 3.9 | +45.4% | 98.7 | 2 | 100 | +4.7% | 0/0 | downtrend: sell signal in 8 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| COP | 47 | STRONG_SELL | -4.6% | 37 | 2.4 | +29.3% | 156.5 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| DT | 47 | STRONG_SELL | -0.5% | 63 | 3.7 | +17.4% | 14.8 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| GEV | 47 | HOLD | +1.0% | 53 | 4.8 | - | 217.6 | 0 | - | - | 0/0 | downtrend: sell signal in 9 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| GOOGL | 47 | STRONG_SELL | -2.1% | 43 | 3.1 | +24.7% | 3,567.2 | 1 | 0 | -8.8% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; no winning trade yet (1 closed, -8.8% avg); dormant: no buy signal reached the Judge in 28 days |
| HOOD | 47 | STRONG_SELL | -6.8% | 52 | 5.2 | +11.8% | 67.6 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| IBM | 47 | STRONG_BUY | +12.0% | 70 | 4.0 | +4.7% | 266.1 | 0 | - | - | 0/6 | ok |
| KDP | 47 | STRONG_SELL | -6.3% | 34 | 2.9 | +70.6% | 46.6 | 0 | - | - | 0/0 | downtrend: sell signal in 9 of the last 11 sessions |
| LLY | 47 | STRONG_SELL | -2.9% | 35 | 2.4 | - | 1,236.2 | 0 | - | - | 0/2 | ok |
| MRK | 47 | STRONG_SELL | -4.8% | 38 | 2.3 | +4.7% | 335.5 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| MSFT | 47 | STRONG_SELL | -8.3% | 44 | 3.2 | +18.8% | 3,406.8 | 3 | 33 | -2.0% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| MSTR* | 47 | STRONG_SELL | -44.8% | 23 | 9.2 | -2.5% | 25.3 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| NOW | 47 | STRONG_SELL | -26.4% | 30 | 4.6 | +20.5% | 81.5 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| NVDA | 47 | STRONG_SELL | -17.9% | 39 | 5.4 | +103.2% | 3,394.6 | 4 | 25 | -0.8% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| PFE | 47 | STRONG_SELL | -9.2% | 32 | 2.7 | -0.4% | 148.8 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| PYPL | 47 | STRONG_SELL | -3.0% | 31 | 2.9 | +2.0% | 46.0 | 1 | 100 | +4.0% | 0/0 | downtrend: sell signal in 9 of the last 11 sessions; analyst consensus is negative (3 buy / 4 sell) |
| RKLB* | 47 | HOLD | +9.9% | 56 | 6.3 | +72.7% | 41.1 | 0 | - | - | 0/0 | downtrend: sell signal in 8 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| TGT | 47 | STRONG_SELL | -1.8% | 36 | 3.4 | +7.1% | 72.1 | 0 | - | - | 0/4 | ok |
| TWLO | 47 | STRONG_SELL | -15.4% | 40 | 4.8 | +19.9% | 27.6 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |

`*` = speculative sleeve. A new name is only flagged on a losing record until it has been in the core 21 days.
