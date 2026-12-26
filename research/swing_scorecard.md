# Swing strategies backtest (2026-12-26)

497 signal days from 2024-12-27 to 2026-12-23, 94148 simulated trades. Entry next open at market, stops fill at the worse of stop or open (gaps count against us). Measured quoted spread for these stocks: median 0.065%, 75th pct 0.127% (394 samples). Win % and t use typical-spread market orders. The bot-slippage column (2c or 0.15% a side) is a stress test.

## Every signal, by strategy and exit plan

| Strategy | Plan | Trades | Win % | Avg days | Gross R | Market orders, typical spread | Market orders, bad spread | Open/close auction orders | Bot slippage (stress test) | t | 1st half | 2nd half |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| earn_gap | t20 | 182 | 33% | 12.4 | -0.193 | -0.204 | -0.214 | -0.200 | -0.243 | -3.17 | -0.065 | -0.343 |
| earn_gap | tr10 | 174 | 24% | 14.6 | -0.298 | -0.309 | -0.319 | -0.305 | -0.348 | -4.26 | -0.107 | -0.511 |
| trend_pb | sma5 | 46857 | 64% | 3.2 | +0.042 | +0.027 | +0.014 | +0.039 | -0.025 | 0.11 | +0.077 | -0.022 |
| trend_pb | t10 | 46076 | 49% | 8.5 | +0.058 | +0.044 | +0.030 | +0.054 | -0.008 | 0.12 | +0.165 | -0.076 |

**Pass the survivor test (net > +0.05R, t > 2, positive in both halves, 200+ trades, positive with market orders at typical and bad spreads and with auction orders): 0**

## Accounts replayed (live rules: 1% risk, cash only, no margin, fractional shares, earnings gaps first)

| Account | Trades | Win % | P&L | $/trading day | Worst trade |
|---|---|---|---|---|---|
| $200 | 425 | 49% | $1.95 | $+0.00 | $-3.51 |
| $250 | 436 | 48% | $0.25 | $+0.00 | $-4.38 |
| $350 | 455 | 47% | $-47.50 | $-0.10 | $-5.25 |
| $400 | 458 | 47% | $-56.00 | $-0.11 | $-6.00 |
| $550 | 464 | 47% | $-21.21 | $-0.04 | $-9.32 |
| $1000 | 477 | 46% | $-35.33 | $-0.07 | $-16.99 |

**All 6 accounts together: $-0.32 per trading day.**
