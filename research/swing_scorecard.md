# Swing strategies backtest (2026-12-05)

497 signal days from 2024-12-06 to 2026-12-03, 97788 simulated trades. Entry next open at market, stops fill at the worse of stop or open (gaps count against us). Measured quoted spread for these stocks: median 0.066%, 75th pct 0.147% (394 samples). Win % and t use typical-spread market orders. The bot-slippage column (2c or 0.15% a side) is a stress test.

## Every signal, by strategy and exit plan

| Strategy | Plan | Trades | Win % | Avg days | Gross R | Market orders, typical spread | Market orders, bad spread | Open/close auction orders | Bot slippage (stress test) | t | 1st half | 2nd half |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| earn_gap | t20 | 168 | 33% | 12.3 | -0.182 | -0.193 | -0.207 | -0.190 | -0.232 | -3.46 | -0.011 | -0.375 |
| earn_gap | tr10 | 156 | 24% | 14.1 | -0.306 | -0.317 | -0.330 | -0.314 | -0.356 | -4.1 | -0.089 | -0.545 |
| trend_pb | sma5 | 48644 | 63% | 3.2 | +0.025 | +0.010 | -0.008 | +0.021 | -0.043 | -0.21 | +0.022 | -0.002 |
| trend_pb | t10 | 48285 | 47% | 8.5 | +0.030 | +0.015 | -0.003 | +0.024 | -0.038 | -0.45 | +0.073 | -0.044 |

**Pass the survivor test (net > +0.05R, t > 2, positive in both halves, 200+ trades, positive with market orders at typical and bad spreads and with auction orders): 0**

## Accounts replayed (live rules: 1% risk, cash only, no margin, fractional shares, earnings gaps first)

| Account | Trades | Win % | P&L | $/trading day | Worst trade |
|---|---|---|---|---|---|
| $200 | 422 | 48% | $4.29 | $+0.01 | $-3.59 |
| $250 | 437 | 48% | $6.85 | $+0.01 | $-4.54 |
| $350 | 451 | 47% | $-40.17 | $-0.08 | $-5.03 |
| $400 | 453 | 47% | $-51.49 | $-0.10 | $-5.68 |
| $550 | 457 | 47% | $-9.15 | $-0.02 | $-9.50 |
| $1000 | 468 | 47% | $-17.90 | $-0.04 | $-17.26 |

**All 6 accounts together: $-0.22 per trading day.**
