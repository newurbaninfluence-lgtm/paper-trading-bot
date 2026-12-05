# Research scorecard (2026-12-05)

Backtest: 540 trading days (2024-10-10 to 2026-12-04), 22859 signals across 2217 stocks. Same rules, fills and slippage as the live bot; candidates picked only from what was known at the open.

All signals together: -0.276R per trade, win rate 42%, t=-35.25.

## Strategies, best to worst

| Strategy | Trades | Per day | Win % | Avg R | Avg R (top 1% removed) | t | 1st half | 2nd half | With news | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| hod_break | 736 | 1.36 | 47% | -0.145 | -0.145 | -3.74 | -0.186 | -0.103 | -0.166 | **off**: loses -0.14R/trade over 736 trades |
| pm_high_break | 731 | 1.35 | 46% | -0.166 | -0.166 | -4.21 | -0.157 | -0.175 | -0.143 | **off**: loses -0.17R/trade over 731 trades |
| orb15 | 1477 | 2.74 | 45% | -0.173 | -0.173 | -6.37 | -0.184 | -0.161 | -0.159 | **off**: decay: last 50 live signals avg -0.15R |
| orb5 | 2489 | 4.61 | 44% | -0.197 | -0.197 | -9.07 | -0.188 | -0.205 | -0.216 | **off**: decay: last 50 live signals avg -0.31R |
| afternoon_hod | 867 | 1.61 | 42% | -0.216 | -0.216 | -6.42 | -0.221 | -0.211 | -0.174 | **off**: decay: last 50 live signals avg -0.43R |
| ema_bounce | 5697 | 10.55 | 42% | -0.257 | -0.257 | -17.12 | -0.247 | -0.267 | -0.258 | **off**: loses -0.26R/trade over 5697 trades |
| bull_flag | 2461 | 4.56 | 43% | -0.258 | -0.258 | -11.43 | -0.252 | -0.264 | -0.302 | **off**: decay: last 50 live signals avg -0.34R |
| failed_breakdown | 2748 | 5.09 | 42% | -0.265 | -0.265 | -12.92 | -0.250 | -0.281 | -0.290 | **off**: decay: last 50 live signals avg -0.25R |
| eod_squeeze | 799 | 1.48 | 37% | -0.313 | -0.407 | -3.57 | -0.127 | -0.499 | -0.219 | **off**: loses -0.31R/trade over 799 trades |
| vwap_pullback | 4854 | 8.99 | 38% | -0.425 | -0.425 | -26.03 | -0.442 | -0.409 | -0.436 | **off**: loses -0.42R/trade over 4854 trades |

t above 2 means the edge is very unlikely to be luck; between 1 and 2 is promising; below 1 is noise.

## Trade filter (learned from conditions)

Tested on the most recent 30% of data it never saw: all signals -0.274R vs filtered -0.123R (2961 of 6858 kept). Filter is **OFF (did not beat taking everything)**.

Conditions that matter most (positive = helps, negative = hurts): log_price +0.21, risk_pct +0.13, orb5 -0.12, vwap_pullback -0.11, orb15 -0.07, minute -0.07, failed_breakdown -0.07, bull_flag +0.07, eod_squeeze -0.06, log_pm_rvol +0.05

## Where the money goes: edge vs trading costs

Gross R = what the setup earned before slippage/spread. Cost R = round-trip slippage as a share of the risk. A strategy only works when gross beats cost.

| Strategy | Gross R | Cost R | Net R |
|---|---|---|---|
| afternoon_hod | +0.028 | 0.244 | -0.216 |
| bull_flag | +0.054 | 0.312 | -0.258 |
| ema_bounce | +0.093 | 0.350 | -0.257 |
| eod_squeeze | +0.024 | 0.337 | -0.313 |
| failed_breakdown | +0.024 | 0.289 | -0.265 |
| hod_break | +0.049 | 0.194 | -0.145 |
| orb15 | +0.029 | 0.202 | -0.173 |
| orb5 | +0.001 | 0.197 | -0.197 |
| pm_high_break | +0.033 | 0.199 | -0.166 |
| vwap_pullback | +0.055 | 0.481 | -0.425 |

**By stock price**

| Group | Trades | Gross R | Cost R | Net R |
|---|---|---|---|---|
| under $5 | 4862 | +0.020 | 0.563 | -0.543 |
| $5-10 | 4097 | +0.055 | 0.322 | -0.267 |
| $10-20 | 4945 | +0.053 | 0.232 | -0.179 |
| $20-50 | 6096 | +0.060 | 0.246 | -0.187 |
| $50+ | 2859 | +0.070 | 0.260 | -0.190 |

**By stop width**

| Group | Trades | Gross R | Cost R | Net R |
|---|---|---|---|---|
| under 1% | 3607 | +0.127 | 0.544 | -0.416 |
| 1-2% | 7730 | +0.063 | 0.303 | -0.240 |
| 2-3% | 5205 | +0.031 | 0.276 | -0.246 |
| 3%+ | 6317 | +0.006 | 0.271 | -0.264 |

## Fixes tested: entry and exit variants

Entry: mkt = market order next bar (current), lim = limit at the signal close, good 3 minutes (no chase). Plan: h2 = half at 1R, rest 2R (current); r3 = all at 3R; tr = half at 1R, trail the rest on the 9 EMA.
Net R below uses the typical measured spread; survivors must also stay positive with the bot's slippage and the worse (75th pct) spread.

Measured quoted spreads at entry (median / 75th pct): under $5 0.46% / 0.69%, $5-10 0.23% / 0.53%, $10-20 0.24% / 0.49%, $20-50 0.24% / 0.44%, $50+ 0.21% / 0.39%. A market order pays about half the spread on the way in and half on the way out.

| Strategy | Entry | Plan | Trades | Fill rate | Gross R | Net R | t | 1st half | 2nd half |
|---|---|---|---|---|---|---|---|---|---|
| ema_bounce | lim | r3 | 5187 | 91% | +0.065 | -0.026 | -1.03 | -0.025 | -0.026 |
| hod_break | lim | h2 | 662 | 90% | +0.005 | -0.035 | -0.87 | -0.070 | -0.001 |
| orb15 | lim | h2 | 1346 | 91% | +0.004 | -0.041 | -1.45 | -0.045 | -0.038 |
| pm_high_break | lim | h2 | 678 | 93% | -0.003 | -0.047 | -1.14 | -0.025 | -0.070 |
| hod_break | lim | tr | 662 | 90% | +0.001 | -0.047 | -1.21 | -0.073 | -0.020 |
| orb15 | lim | tr | 1346 | 91% | +0.003 | -0.049 | -1.79 | -0.071 | -0.027 |
| ema_bounce | lim | h2 | 5187 | 91% | +0.011 | -0.063 | -3.99 | -0.056 | -0.070 |
| hod_break | lim | r3 | 662 | 90% | -0.010 | -0.065 | -1.13 | -0.148 | +0.018 |
| afternoon_hod | lim | h2 | 773 | 89% | -0.013 | -0.073 | -1.98 | -0.090 | -0.056 |
| bull_flag | lim | r3 | 2208 | 90% | -0.003 | -0.080 | -2.16 | -0.136 | -0.023 |
| bull_flag | lim | h2 | 2208 | 90% | -0.019 | -0.081 | -3.42 | -0.085 | -0.078 |
| afternoon_hod | lim | tr | 773 | 89% | -0.013 | -0.081 | -2.25 | -0.114 | -0.049 |
| pm_high_break | lim | tr | 678 | 93% | -0.029 | -0.082 | -2.09 | -0.060 | -0.105 |
| orb15 | lim | r3 | 1346 | 91% | -0.026 | -0.083 | -2.07 | -0.073 | -0.094 |
| ema_bounce | lim | tr | 5187 | 91% | +0.003 | -0.087 | -5.46 | -0.067 | -0.107 |

**Survivors (net > +0.05R, t > 2, positive in both halves, 200+ trades): 0** (none yet)

## Path to $20/day

Current 6 accounts replayed over the backtest with every live rule (1 trade/day, price cap, on/off, filter):

| Account | $/day | Days traded | Worst day |
|---|---|---|---|
| $200 | $+0.00 | 0/540 | $0.00 |
| $250 | $+0.00 | 0/540 | $0.00 |
| $350 | $+0.00 | 0/540 | $0.00 |
| $400 | $+0.00 | 0/540 | $0.00 |
| $550 | $+0.00 | 0/540 | $0.00 |
| $1000 | $+0.00 | 0/540 | $0.00 |

**All accounts: $+0.00/day.**
The current setup does not show a positive edge after costs, so more money would only lose faster. Fix the strategy list first.
