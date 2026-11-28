# Swing strategies backtest (2026-11-28)

497 signal days from 2024-11-29 to 2026-11-25, 99158 simulated trades. Entry next open at market, stops fill at the worse of stop or open (gaps count against us). Measured quoted spread for these stocks: median 0.059%, 75th pct 0.129% (392 samples). Win % and t use typical-spread market orders. The bot-slippage column (2c or 0.15% a side) is a stress test.

## Every signal, by strategy and exit plan

| Strategy | Plan | Trades | Win % | Avg days | Gross R | Market orders, typical spread | Market orders, bad spread | Open/close auction orders | Bot slippage (stress test) | t | 1st half | 2nd half |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| earn_gap | t20 | 158 | 29% | 11.8 | -0.251 | -0.261 | -0.272 | -0.258 | -0.301 | -4.3 | -0.022 | -0.499 |
| earn_gap | tr10 | 156 | 24% | 14.1 | -0.306 | -0.316 | -0.327 | -0.313 | -0.356 | -4.09 | -0.088 | -0.544 |
| trend_pb | sma5 | 49377 | 63% | 3.2 | +0.017 | +0.004 | -0.012 | +0.014 | -0.051 | -0.58 | +0.003 | +0.005 |
| trend_pb | t10 | 48383 | 46% | 8.4 | +0.011 | -0.003 | -0.019 | +0.005 | -0.058 | -0.63 | +0.019 | -0.025 |

**Pass the survivor test (net > +0.05R, t > 2, positive in both halves, 200+ trades, positive with market orders at typical and bad spreads and with auction orders): 0**

## Accounts replayed (live rules: 1% risk, cash only, no margin, fractional shares, earnings gaps first)

| Account | Trades | Win % | P&L | $/trading day | Worst trade |
|---|---|---|---|---|---|
| $200 | 425 | 48% | $-4.25 | $-0.01 | $-3.49 |
| $250 | 441 | 48% | $4.87 | $+0.01 | $-4.61 |
| $350 | 452 | 47% | $-40.34 | $-0.08 | $-5.17 |
| $400 | 457 | 47% | $-33.18 | $-0.07 | $-5.91 |
| $550 | 458 | 48% | $5.47 | $+0.01 | $-10.00 |
| $1000 | 471 | 47% | $1.88 | $+0.00 | $-17.94 |

**All 6 accounts together: $-0.13 per trading day.**
