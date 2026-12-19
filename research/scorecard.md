# Research scorecard (2026-12-19)

Backtest: 550 trading days (2024-10-10 to 2026-12-18), 23313 signals across 2234 stocks. Same rules, fills and slippage as the live bot; candidates picked only from what was known at the open.

All signals together: -0.277R per trade, win rate 42%, t=-35.75.

## Strategies, best to worst

| Strategy | Trades | Per day | Win % | Avg R | Avg R (top 1% removed) | t | 1st half | 2nd half | With news | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| hod_break | 757 | 1.38 | 47% | -0.150 | -0.150 | -3.94 | -0.180 | -0.120 | -0.157 | **off**: decay: last 50 live signals avg -0.15R |
| pm_high_break | 747 | 1.36 | 46% | -0.158 | -0.158 | -4.02 | -0.154 | -0.161 | -0.142 | **off**: loses -0.16R/trade over 747 trades |
| orb15 | 1512 | 2.75 | 45% | -0.170 | -0.170 | -6.34 | -0.188 | -0.152 | -0.153 | **off**: decay: last 50 live signals avg -0.23R |
| orb5 | 2546 | 4.63 | 44% | -0.198 | -0.198 | -9.26 | -0.184 | -0.212 | -0.214 | **off**: decay: last 50 live signals avg -0.21R |
| afternoon_hod | 886 | 1.61 | 42% | -0.211 | -0.211 | -6.31 | -0.234 | -0.187 | -0.177 | **off**: decay: last 50 live signals avg -0.45R |
| bull_flag | 2504 | 4.55 | 43% | -0.258 | -0.258 | -11.52 | -0.254 | -0.262 | -0.302 | **off**: decay: last 50 live signals avg -0.41R |
| ema_bounce | 5802 | 10.55 | 42% | -0.264 | -0.264 | -17.73 | -0.253 | -0.274 | -0.258 | **off**: decay: last 50 live signals avg -0.44R |
| failed_breakdown | 2800 | 5.09 | 42% | -0.265 | -0.265 | -13.02 | -0.259 | -0.270 | -0.287 | **off**: loses -0.27R/trade over 2800 trades |
| eod_squeeze | 817 | 1.49 | 37% | -0.297 | -0.398 | -3.43 | -0.136 | -0.457 | -0.222 | **off**: loses -0.30R/trade over 817 trades |
| vwap_pullback | 4942 | 8.99 | 38% | -0.428 | -0.428 | -26.39 | -0.440 | -0.415 | -0.434 | **off**: decay: last 50 live signals avg -0.53R |

t above 2 means the edge is very unlikely to be luck; between 1 and 2 is promising; below 1 is noise.

## Trade filter (learned from conditions)

Tested on the most recent 30% of data it never saw: all signals -0.283R vs filtered -0.101R (2558 of 6994 kept). Filter is **OFF (did not beat taking everything)**.

Conditions that matter most (positive = helps, negative = hurts): log_price +0.21, risk_pct +0.13, vwap_pullback -0.13, orb5 -0.12, minute -0.07, failed_breakdown -0.07, orb15 -0.07, bull_flag +0.06, log_pm_rvol +0.05, eod_squeeze -0.05

## Where the money goes: edge vs trading costs

Gross R = what the setup earned before slippage/spread. Cost R = round-trip slippage as a share of the risk. A strategy only works when gross beats cost.

| Strategy | Gross R | Cost R | Net R |
|---|---|---|---|
| afternoon_hod | +0.033 | 0.244 | -0.211 |
| bull_flag | +0.055 | 0.313 | -0.258 |
| ema_bounce | +0.088 | 0.352 | -0.264 |
| eod_squeeze | +0.039 | 0.336 | -0.297 |
| failed_breakdown | +0.026 | 0.291 | -0.265 |
| hod_break | +0.045 | 0.196 | -0.150 |
| orb15 | +0.033 | 0.203 | -0.170 |
| orb5 | +0.001 | 0.199 | -0.198 |
| pm_high_break | +0.043 | 0.201 | -0.158 |
| vwap_pullback | +0.054 | 0.482 | -0.428 |

**By stock price**

| Group | Trades | Gross R | Cost R | Net R |
|---|---|---|---|---|
| under $5 | 5015 | +0.021 | 0.563 | -0.541 |
| $5-10 | 4220 | +0.054 | 0.324 | -0.270 |
| $10-20 | 5009 | +0.047 | 0.232 | -0.186 |
| $20-50 | 6180 | +0.063 | 0.246 | -0.183 |
| $50+ | 2889 | +0.073 | 0.260 | -0.186 |

**By stop width**

| Group | Trades | Gross R | Cost R | Net R |
|---|---|---|---|---|
| under 1% | 3668 | +0.127 | 0.544 | -0.417 |
| 1-2% | 7882 | +0.064 | 0.304 | -0.240 |
| 2-3% | 5307 | +0.031 | 0.278 | -0.247 |
| 3%+ | 6456 | +0.005 | 0.272 | -0.267 |

## Fixes tested: entry and exit variants

Entry: mkt = market order next bar (current), lim = limit at the signal close, good 3 minutes (no chase). Plan: h2 = half at 1R, rest 2R (current); r3 = all at 3R; tr = half at 1R, trail the rest on the 9 EMA.
Net R below uses the typical measured spread; survivors must also stay positive with the bot's slippage and the worse (75th pct) spread.

Measured quoted spreads at entry (median / 75th pct): under $5 0.46% / 0.69%, $5-10 0.23% / 0.53%, $10-20 0.24% / 0.49%, $20-50 0.24% / 0.44%, $50+ 0.21% / 0.39%. A market order pays about half the spread on the way in and half on the way out.

| Strategy | Entry | Plan | Trades | Fill rate | Gross R | Net R | t | 1st half | 2nd half |
|---|---|---|---|---|---|---|---|---|---|
| ema_bounce | lim | r3 | 5276 | 91% | +0.057 | -0.034 | -1.4 | -0.029 | -0.039 |
| orb15 | lim | h2 | 1380 | 91% | +0.010 | -0.035 | -1.24 | -0.047 | -0.024 |
| hod_break | lim | h2 | 682 | 90% | +0.003 | -0.037 | -0.93 | -0.065 | -0.010 |
| pm_high_break | lim | h2 | 692 | 93% | +0.002 | -0.041 | -1.0 | -0.026 | -0.057 |
| orb15 | lim | tr | 1380 | 91% | +0.008 | -0.044 | -1.61 | -0.070 | -0.018 |
| hod_break | lim | tr | 682 | 90% | -0.002 | -0.049 | -1.3 | -0.073 | -0.026 |
| ema_bounce | lim | h2 | 5276 | 91% | +0.006 | -0.068 | -4.37 | -0.061 | -0.076 |
| hod_break | lim | r3 | 682 | 90% | -0.015 | -0.070 | -1.23 | -0.134 | -0.006 |
| afternoon_hod | lim | h2 | 789 | 89% | -0.012 | -0.072 | -1.97 | -0.094 | -0.050 |
| pm_high_break | lim | tr | 692 | 93% | -0.022 | -0.076 | -1.95 | -0.058 | -0.094 |
| bull_flag | lim | r3 | 2242 | 90% | -0.002 | -0.079 | -2.16 | -0.134 | -0.025 |
| orb15 | lim | r3 | 1380 | 91% | -0.022 | -0.080 | -1.99 | -0.086 | -0.073 |
| bull_flag | lim | h2 | 2242 | 90% | -0.018 | -0.081 | -3.42 | -0.088 | -0.074 |
| afternoon_hod | lim | tr | 789 | 89% | -0.013 | -0.081 | -2.27 | -0.115 | -0.048 |
| orb15 | mkt | h2 | 1508 | 100% | +0.026 | -0.086 | -3.18 | -0.096 | -0.077 |

**Survivors (net > +0.05R, t > 2, positive in both halves, 200+ trades): 0** (none yet)

## Path to $20/day

Current 6 accounts replayed over the backtest with every live rule (1 trade/day, price cap, on/off, filter):

| Account | $/day | Days traded | Worst day |
|---|---|---|---|
| $200 | $+0.00 | 0/550 | $0.00 |
| $250 | $+0.00 | 0/550 | $0.00 |
| $350 | $+0.00 | 0/550 | $0.00 |
| $400 | $+0.00 | 0/550 | $0.00 |
| $550 | $+0.00 | 0/550 | $0.00 |
| $1000 | $+0.00 | 0/550 | $0.00 |

**All accounts: $+0.00/day.**
The current setup does not show a positive edge after costs, so more money would only lose faster. Fix the strategy list first.
