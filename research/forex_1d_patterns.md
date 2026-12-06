# Forex pattern finder, 1d bars (2026-12-06)

Data: 1d bars, 2023-02-27 to 2026-11-13, 5 markets (AUDUSD, EURUSD, GBPUSD, USDCAD, USDJPY).
**Hunt** period: before 2025-11-01. **Exam** period: 2025-11-01 on (never seen while hunting).
Costs: typical retail spread + slippage per pair (EURUSD 1.2 pips), long and short.
Rules tested: 564. R = profit in units of the risk per trade (1R = the stop distance). Net = after costs.

## Result: 2 of the hunt's top 15 passed the exam

Pass = strong on the hunt (t 2+), still positive after costs on the exam (t 2+), at least 30 exam trades, and making money in at least half the markets.
Luck check: on fake random-walk data this finder still lets roughly 1 rule in 20 through by chance, so a PASS earns paper trading, never real money straight away.

| # | Rule | Filter | Side | Exit | Hunt trades | Hunt net R | Hunt t | Exam trades | Exam gross R | Exam net R | Exam win % | Exam t | Markets up | Verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | band_fade_2.5sd | any | short | stop2_hold4bars | 50 | +0.242 | +2.5 | 15 | -0.129 | -0.142 | 47% | -0.9 | 1/5 | lost on exam |
| 2 | day_fri | any | long | stop2_hold4bars | 695 | +0.048 | +2.1 | 270 | +0.115 | +0.102 | 59% | +2.8 | 5/5 | **PASS** |
| 3 | day_fri | with_trend | long | stop2_hold4bars | 385 | +0.062 | +2.0 | 146 | +0.168 | +0.154 | 62% | +3.1 | 5/5 | **PASS** |
| 4 | big_move_4bars_1.5atr_fade | any | long | stop2_tgt2 | 185 | +0.142 | +2.0 | 71 | -0.072 | -0.086 | 46% | -0.7 | 1/5 | lost on exam |
| 5 | band_fade_2.5sd | any | short | stop3_trail_exit_below_ema50 | 51 | +0.103 | +1.9 | 17 | -0.010 | -0.018 | 47% | -0.3 | 2/5 | lost on exam |
| 6 | big_move_4bars_1.5atr_fade | any | long | stop2_hold24bars | 145 | +0.215 | +1.8 | 62 | +0.056 | +0.042 | 42% | +0.2 | 2/5 | weak on hunt |
| 7 | ema50_cross | any | long | stop1.5_tgt3 | 97 | +0.274 | +1.8 | 38 | +0.301 | +0.284 | 45% | +1.2 | 4/5 | weak on hunt |
| 8 | ema50_cross | with_trend | long | stop2_hold12bars | 77 | +0.225 | +1.7 | 24 | +0.104 | +0.091 | 54% | +0.5 | 2/5 | weak on hunt |
| 9 | big_move_4bars_1.5atr_fade | any | long | stop3_trail_exit_below_ema50 | 225 | +0.062 | +1.7 | 96 | -0.107 | -0.116 | 43% | -3.3 | 0/5 | lost on exam |
| 10 | band_fade_2.0sd | any | long | stop1.5_tgt3 | 81 | +0.281 | +1.7 | 42 | -0.063 | -0.080 | 31% | -0.4 | 2/5 | lost on exam |
| 11 | ema50_cross | any | long | stop2_hold12bars | 106 | +0.185 | +1.7 | 39 | +0.092 | +0.079 | 51% | +0.5 | 3/5 | weak on hunt |
| 12 | ema50_cross | with_trend | long | stop2_hold24bars | 69 | +0.264 | +1.6 | 23 | +0.211 | +0.198 | 52% | +0.8 | 4/5 | weak on hunt |
| 13 | big_move_4bars_1.5atr_fade | any | long | stop2_hold12bars | 181 | +0.126 | +1.6 | 73 | -0.005 | -0.019 | 49% | -0.2 | 2/5 | lost on exam |
| 14 | ema50_cross | any | long | stop2_hold24bars | 93 | +0.206 | +1.5 | 36 | +0.235 | +0.222 | 50% | +1.0 | 3/5 | weak on hunt |
| 15 | ema50_cross | with_trend | long | stop1.5_tgt3 | 71 | +0.260 | +1.5 | 25 | +0.314 | +0.297 | 44% | +1.0 | 4/5 | weak on hunt |

## Reality check

- Rules positive on the hunt (after costs): 116 of 341.
- Of those, still positive on the exam: 49.
- Best exam result of ANY rule (pure hindsight, for comparison only): +0.507R (big_move_12bars_1.5atr_follow). Picking from the exam itself is the curve-fitting trap.
- Average rule before costs on the exam: +0.055R; after costs: +0.041R.
- Buy and hold over the exam period: AUDUSD +3%, EURUSD -4%, GBPUSD +1%, USDCAD +2%, USDJPY +4%.
