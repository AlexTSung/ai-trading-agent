# Core universe review — 2026-12-15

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
| AAPL | 41 | STRONG_SELL | -3.9% | 34 | 2.0 | +11.7% | 4,834.4 | 2 | 50 | +5.3% | 0/6 | ok |
| AMZN | 41 | STRONG_SELL | -1.2% | 48 | 3.1 | +12.1% | 2,738.8 | 0 | - | - | 0/4 | ok |
| ASTS* | 41 | STRONG_SELL | -35.2% | 43 | 10.2 | +187.1% | 9.4 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| BBAI* | 41 | STRONG_SELL | -25.1% | 47 | 9.2 | +31.5% | 0.8 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| CEG | 41 | STRONG_SELL | -9.7% | 42 | 4.4 | +45.4% | 82.9 | 2 | 100 | +4.7% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| COP | 41 | STRONG_SELL | -10.0% | 36 | 2.6 | +29.3% | 148.1 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| DT | 41 | STRONG_SELL | -12.2% | 51 | 4.1 | +17.4% | 13.3 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| GEV | 41 | STRONG_SELL | -15.8% | 43 | 5.7 | - | 186.3 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| GOOGL | 41 | STRONG_SELL | -12.2% | 39 | 3.6 | +24.7% | 3,277.5 | 1 | 0 | -8.8% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; no winning trade yet (1 closed, -8.8% avg); dormant: no buy signal reached the Judge in 28 days |
| HOOD | 41 | STRONG_SELL | -20.9% | 49 | 5.9 | +11.8% | 60.3 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| IBM | 41 | STRONG_BUY | +9.9% | 72 | 3.8 | +4.7% | 255.9 | 0 | - | - | 0/6 | ok |
| KDP | 41 | STRONG_SELL | -4.8% | 29 | 2.8 | +70.6% | 47.1 | 0 | - | - | 0/1 | ok |
| LLY | 41 | WEAK_BUY | +1.8% | 49 | 2.6 | - | 1,282.0 | 0 | - | - | 0/6 | ok |
| MRK | 41 | STRONG_SELL | -3.2% | 59 | 2.5 | +4.7% | 342.6 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| MSFT | 41 | STRONG_SELL | -15.9% | 26 | 3.4 | +18.8% | 3,179.8 | 3 | 33 | -2.0% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| MSTR* | 41 | STRONG_SELL | -48.7% | 28 | 11.0 | -2.5% | 25.4 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| NOW | 41 | STRONG_SELL | -30.8% | 24 | 4.9 | +20.5% | 81.0 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| NVDA | 41 | STRONG_SELL | -32.4% | 19 | 6.8 | +103.2% | 2,966.9 | 4 | 25 | -0.8% | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| PFE | 41 | STRONG_SELL | -3.4% | 56 | 2.2 | -0.4% | 159.4 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions |
| PYPL | 41 | STRONG_SELL | -4.8% | 46 | 3.2 | +2.0% | 45.2 | 1 | 100 | +4.0% | 0/1 | analyst consensus is negative (3 buy / 4 sell) |
| RKLB* | 41 | STRONG_SELL | -0.2% | 62 | 6.8 | +72.7% | 38.3 | 0 | - | - | 0/0 | downtrend: sell signal in 10 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |
| TGT | 41 | WEAK_BUY | +1.0% | 43 | 3.1 | +7.1% | 73.7 | 0 | - | - | 0/6 | ok |
| TWLO | 41 | STRONG_SELL | -23.6% | 36 | 4.5 | +19.9% | 26.2 | 0 | - | - | 0/0 | downtrend: sell signal in 11 of the last 11 sessions; dormant: no buy signal reached the Judge in 28 days |

`*` = speculative sleeve. A new name is only flagged on a losing record until it has been in the core 21 days.
