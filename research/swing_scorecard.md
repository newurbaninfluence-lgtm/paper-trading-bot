# Swing strategies backtest (2026-12-13)

497 signal days from 2024-12-13 to 2026-12-10, 96352 simulated trades. Entry next open at market, stops fill at the worse of stop or open (gaps count against us). Measured quoted spread for these stocks: median 0.063%, 75th pct 0.136% (387 samples). Win % and t use typical-spread market orders. The bot-slippage column (2c or 0.15% a side) is a stress test.

## Every signal, by strategy and exit plan

| Strategy | Plan | Trades | Win % | Avg days | Gross R | Market orders, typical spread | Market orders, bad spread | Open/close auction orders | Bot slippage (stress test) | t | 1st half | 2nd half |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| earn_gap | t20 | 175 | 33% | 12.3 | -0.193 | -0.204 | -0.216 | -0.201 | -0.243 | -3.58 | -0.040 | -0.365 |
| earn_gap | tr10 | 165 | 23% | 14.1 | -0.327 | -0.338 | -0.350 | -0.334 | -0.377 | -4.63 | -0.108 | -0.564 |
| trend_pb | sma5 | 47602 | 64% | 3.2 | +0.039 | +0.025 | +0.008 | +0.036 | -0.028 | -0.22 | +0.058 | -0.008 |
| trend_pb | t10 | 47478 | 49% | 8.5 | +0.054 | +0.040 | +0.023 | +0.049 | -0.013 | -0.15 | +0.129 | -0.049 |

**Pass the survivor test (net > +0.05R, t > 2, positive in both halves, 200+ trades, positive with market orders at typical and bad spreads and with auction orders): 0**

## Accounts replayed (live rules: 1% risk, cash only, no margin, fractional shares, earnings gaps first)

| Account | Trades | Win % | P&L | $/trading day | Worst trade |
|---|---|---|---|---|---|
| $200 | 428 | 49% | $17.88 | $+0.04 | $-3.83 |
| $250 | 437 | 50% | $20.35 | $+0.04 | $-4.73 |
| $350 | 449 | 48% | $-17.76 | $-0.04 | $-5.34 |
| $400 | 458 | 47% | $-25.37 | $-0.05 | $-6.02 |
| $550 | 459 | 48% | $17.21 | $+0.03 | $-10.08 |
| $1000 | 469 | 47% | $37.97 | $+0.08 | $-18.33 |

**All 6 accounts together: $+0.10 per trading day.**
At the same edge, $20/day needs about 198.9x the money (about $546,937 total).
