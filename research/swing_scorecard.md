# Swing strategies backtest (2026-12-19)

497 signal days from 2024-12-20 to 2026-12-17, 94382 simulated trades. Entry next open at market, stops fill at the worse of stop or open (gaps count against us). Measured quoted spread for these stocks: median 0.052%, 75th pct 0.117% (390 samples). Win % and t use typical-spread market orders. The bot-slippage column (2c or 0.15% a side) is a stress test.

## Every signal, by strategy and exit plan

| Strategy | Plan | Trades | Win % | Avg days | Gross R | Market orders, typical spread | Market orders, bad spread | Open/close auction orders | Bot slippage (stress test) | t | 1st half | 2nd half |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| earn_gap | t20 | 181 | 33% | 12.3 | -0.195 | -0.204 | -0.215 | -0.202 | -0.245 | -3.19 | -0.052 | -0.355 |
| earn_gap | tr10 | 172 | 23% | 14.4 | -0.329 | -0.337 | -0.348 | -0.335 | -0.378 | -4.56 | -0.094 | -0.580 |
| trend_pb | sma5 | 46848 | 65% | 3.2 | +0.042 | +0.030 | +0.016 | +0.040 | -0.024 | 0.22 | +0.081 | -0.020 |
| trend_pb | t10 | 46023 | 49% | 8.5 | +0.057 | +0.045 | +0.031 | +0.052 | -0.010 | 0.07 | +0.167 | -0.077 |

**Pass the survivor test (net > +0.05R, t > 2, positive in both halves, 200+ trades, positive with market orders at typical and bad spreads and with auction orders): 0**

## Accounts replayed (live rules: 1% risk, cash only, no margin, fractional shares, earnings gaps first)

| Account | Trades | Win % | P&L | $/trading day | Worst trade |
|---|---|---|---|---|---|
| $200 | 427 | 49% | $30.82 | $+0.06 | $-4.02 |
| $250 | 440 | 49% | $24.19 | $+0.05 | $-4.90 |
| $350 | 450 | 48% | $-4.74 | $-0.01 | $-5.60 |
| $400 | 456 | 47% | $-3.99 | $-0.01 | $-6.26 |
| $550 | 457 | 48% | $52.86 | $+0.11 | $-10.77 |
| $1000 | 465 | 47% | $101.51 | $+0.20 | $-19.59 |

**All 6 accounts together: $+0.40 per trading day.**
At the same edge, $20/day needs about 49.8x the money (about $137,055 total).
