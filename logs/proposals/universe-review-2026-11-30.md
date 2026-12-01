# Core universe review — 2026-11-30

23 core names (4 speculative: MSTR, RKLB, ASTS, BBAI). Based on 11 research sessions and 21 Judge runs. **Suggestions only: nothing here has been changed.**

## Suggested cuts
- **NVDA**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **GOOGL**: downtrend: sell signal in 11 of the last 11 sessions; no winning trade yet (1 closed, -8.8% avg); dormant: no buy signal reached the Judge in 28 days
- **CEG**: downtrend: sell signal in 10 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **GEV**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **NOW**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **HOOD**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **TWLO**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **MSTR** (speculative): downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **RKLB** (speculative): downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **ASTS** (speculative): downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **BBAI** (speculative): downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days

To act: `python3 universe_review.py cut SYMBOL "reason"`. This stops new buys only. An open position keeps its stop-loss and exit rules.

## Suggested additions
- None met the bar (2+ approval days, score >= 8.0, market cap >= $2B, no losing record).

## Core names

| Symbol | Days | Signal | vs MA50 | RSI | ATR% | Rev growth | Cap $B | Trades | Win% | Avg P&L | 7d Judge (appr/scored) | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AAPL | 26 | STRONG_BUY | +2.5% | 52 | 2.1 | +11.7% | 5,144.4 | 2 | 50 | +5.3% | 0/6 | ok |
| AMZN | 26 | WEAK_BUY | +1.1% | 45 | 3.9 | +12.1% | 2,797.8 | 0 | - | - | 0/2 | ok |
| ASTS* | 26 | STRONG_SELL | -33.1% | 36 | 11.4 | +187.1% | 11.5 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| BBAI* | 26 | STRONG_SELL | -16.8% | 30 | 9.0 | +31.5% | 0.9 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| CEG | 26 | STRONG_SELL | -9.4% | 32 | 4.8 | +45.4% | 84.3 | 2 | 100 | +4.7% | 0/0 | downtrend: sell signal in 10 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| COP | 26 | STRONG_BUY | +0.8% | 57 | 2.5 | +29.3% | 163.7 | 0 | - | - | 1/1 | downtrend: sell signal in 8 of the last 11 sessions |
| DT | 26 | STRONG_SELL | -15.4% | 60 | 4.1 | +17.4% | 13.3 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| GEV | 26 | STRONG_SELL | -11.5% | 43 | 6.5 | - | 205.3 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| GOOGL | 26 | STRONG_SELL | -6.6% | 53 | 4.2 | +24.7% | 3,628.7 | 1 | 0 | -8.8% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; no winning trade yet (1 closed, -8.8% avg); dormant: no buy signal reached the Judge in 28 days |
| HOOD | 26 | STRONG_SELL | -26.3% | 32 | 6.8 | +11.8% | 62.4 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| IBM | 26 | STRONG_BUY | +3.3% | 49 | 2.7 | +4.7% | 231.8 | 0 | - | - | 1/4 | ok |
| KDP | 26 | WEAK_BUY | +0.2% | 37 | 3.6 | +70.6% | 48.7 | 0 | - | - | 0/6 | ok |
| LLY | 26 | WEAK_BUY | +7.9% | 46 | 2.5 | - | 1,311.7 | 0 | - | - | 0/6 | ok |
| MRK | 26 | STRONG_SELL | -1.9% | 39 | 2.8 | +4.7% | 350.5 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| MSFT | 26 | STRONG_SELL | -6.4% | 20 | 3.3 | +18.8% | 3,618.0 | 3 | 33 | -2.0% | 0/1 | downtrend: sell signal in 11 of the last 11 sessions |
| MSTR* | 26 | STRONG_SELL | -40.3% | 17 | 9.9 | -2.5% | 33.9 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| NOW | 26 | STRONG_SELL | -26.4% | 31 | 4.9 | +20.5% | 94.1 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| NVDA | 26 | STRONG_SELL | -24.1% | 39 | 9.6 | +103.2% | 3,683.6 | 4 | 25 | -0.8% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| PFE | 26 | STRONG_SELL | -1.2% | 40 | 2.0 | -0.4% | 163.0 | 0 | - | - | 0/6 | downtrend: sell signal in 10 of the last 11 sessions |
| PYPL | 26 | STRONG_BUY | +4.8% | 47 | 2.8 | +2.0% | 49.1 | 1 | 100 | +4.0% | 0/5 | ok |
| RKLB* | 26 | STRONG_SELL | -9.4% | 45 | 9.4 | +72.7% | 36.5 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| TGT | 26 | STRONG_BUY | +8.0% | 58 | 3.1 | +7.1% | 77.4 | 0 | - | - | 0/6 | ok |
| TWLO | 26 | STRONG_SELL | -22.8% | 39 | 5.9 | +19.9% | 29.0 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |

`*` = speculative sleeve. A new name is only flagged on a losing record until it has been in the core 21 days.
