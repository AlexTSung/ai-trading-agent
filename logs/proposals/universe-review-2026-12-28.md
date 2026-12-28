# Core universe review — 2026-12-28

23 core names (4 speculative: MSTR, RKLB, ASTS, BBAI). Based on 11 research sessions and 21 Judge runs. **Suggestions only: nothing here has been changed.**

## Suggested cuts
- **MSFT**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **NVDA**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **GOOGL**: downtrend: sell signal in 9 of the last 11 sessions; no winning trade yet (1 closed, -8.8% avg); dormant: no buy signal reached the Judge in 28 days
- **PYPL**: downtrend: sell signal in 11 of the last 11 sessions; analyst consensus is negative (3 buy / 4 sell)
- **MRK**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **NOW**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **HOOD**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **TWLO**: downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **MSTR** (speculative): downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **ASTS** (speculative): downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days
- **BBAI** (speculative): downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days

To act: `python3 universe_review.py cut SYMBOL "reason"`. This stops new buys only. An open position keeps its stop-loss and exit rules.

## Suggested additions
- None met the bar (2+ approval days, score >= 8.0, market cap >= $2B, no losing record).

## Core names

| Symbol | Days | Signal | vs MA50 | RSI | ATR% | Rev growth | Cap $B | Trades | Win% | Avg P&L | 7d Judge (appr/scored) | Flags |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AAPL | 54 | STRONG_SELL | -0.6% | 45 | 1.8 | +11.7% | 4,995.6 | 2 | 50 | +5.3% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| AMZN | 54 | STRONG_BUY | +6.2% | 71 | 2.2 | +12.1% | 2,963.2 | 0 | - | - | 0/5 | ok |
| ASTS* | 54 | STRONG_SELL | -15.8% | 49 | 9.7 | +187.1% | 10.6 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| BBAI* | 54 | STRONG_SELL | -16.3% | 43 | 7.0 | +31.5% | 0.8 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| CEG | 54 | HOLD | +6.7% | 68 | 3.3 | +45.4% | 96.7 | 2 | 100 | +4.7% | 0/0 | dormant: no buy signal reached the Judge in 28 days |
| COP | 54 | STRONG_SELL | -0.5% | 53 | 2.2 | +29.3% | 162.7 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| DT | 54 | HOLD | +4.3% | 69 | 2.9 | +17.4% | 15.2 | 0 | - | - | 0/0 | dormant: no buy signal reached the Judge in 28 days |
| GEV | 54 | HOLD | +1.9% | 68 | 3.6 | - | 216.0 | 0 | - | - | 0/0 | dormant: no buy signal reached the Judge in 28 days |
| GOOGL | 54 | STRONG_SELL | -0.4% | 52 | 2.8 | +24.7% | 3,567.2 | 1 | 0 | -8.8% | 0/0 | downtrend: sell signal in 9 of the last 11 sessions; no winning trade yet (1 closed, -8.8% avg); dormant: no buy signal reached the Judge in 28 days |
| HOOD | 54 | STRONG_SELL | -5.4% | 58 | 4.8 | +11.8% | 66.5 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| IBM | 54 | STRONG_BUY | +10.3% | 61 | 3.1 | +4.7% | 266.3 | 0 | - | - | 0/6 | ok |
| KDP | 54 | STRONG_SELL | -4.1% | 36 | 2.4 | +70.6% | 47.6 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| LLY | 54 | STRONG_SELL | -1.4% | 25 | 1.9 | - | 1,266.0 | 0 | - | - | 0/0 | downtrend: sell signal in 9 of the last 11 sessions |
| MRK | 54 | STRONG_SELL | -2.9% | 38 | 1.9 | +4.7% | 340.8 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| MSFT | 54 | STRONG_SELL | -6.2% | 52 | 2.8 | +18.8% | 3,443.8 | 3 | 33 | -2.0% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| MSTR* | 54 | STRONG_SELL | -35.1% | 48 | 7.0 | -2.5% | 27.7 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| NOW | 54 | STRONG_SELL | -21.7% | 43 | 3.6 | +20.5% | 82.6 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| NVDA | 54 | STRONG_SELL | -14.4% | 60 | 4.6 | +103.2% | 3,404.4 | 4 | 25 | -0.8% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| PFE | 54 | STRONG_SELL | -6.4% | 30 | 2.3 | -0.4% | 152.3 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| PYPL | 54 | STRONG_SELL | -0.5% | 45 | 2.4 | +2.0% | 47.2 | 1 | 100 | +4.0% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; analyst consensus is negative (3 buy / 4 sell) |
| RKLB* | 54 | STRONG_SELL | -1.8% | 49 | 6.8 | +72.7% | 36.5 | 0 | - | - | 0/4 | ok |
| TGT | 54 | STRONG_SELL | -0.2% | 31 | 3.0 | +7.1% | 73.4 | 0 | - | - | 0/0 | ok |
| TWLO | 54 | STRONG_SELL | -14.0% | 44 | 4.5 | +19.9% | 27.0 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |

`*` = speculative sleeve. A new name is only flagged on a losing record until it has been in the core 21 days.
