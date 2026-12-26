# Research scorecard (2026-12-26)

Backtest: 554 trading days (2024-10-10 to 2026-12-24), 23484 signals across 2246 stocks. Same rules, fills and slippage as the live bot; candidates picked only from what was known at the open.

All signals together: -0.279R per trade, win rate 42%, t=-36.24.

## Strategies, best to worst

| Strategy | Trades | Per day | Win % | Avg R | Avg R (top 1% removed) | t | 1st half | 2nd half | With news | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| hod_break | 759 | 1.37 | 47% | -0.148 | -0.148 | -3.88 | -0.182 | -0.114 | -0.157 | **off**: loses -0.15R/trade over 759 trades |
| pm_high_break | 751 | 1.36 | 46% | -0.154 | -0.154 | -3.93 | -0.159 | -0.149 | -0.142 | **off**: loses -0.15R/trade over 751 trades |
| orb15 | 1522 | 2.75 | 45% | -0.173 | -0.173 | -6.47 | -0.185 | -0.160 | -0.153 | **off**: loses -0.17R/trade over 1522 trades |
| orb5 | 2568 | 4.64 | 44% | -0.200 | -0.200 | -9.4 | -0.185 | -0.215 | -0.214 | **off**: decay: last 50 live signals avg -0.42R |
| afternoon_hod | 890 | 1.61 | 42% | -0.213 | -0.213 | -6.41 | -0.236 | -0.191 | -0.176 | **off**: decay: last 50 live signals avg -0.47R |
| bull_flag | 2530 | 4.57 | 43% | -0.261 | -0.261 | -11.74 | -0.249 | -0.274 | -0.301 | **off**: decay: last 50 live signals avg -0.38R |
| ema_bounce | 5844 | 10.55 | 42% | -0.267 | -0.267 | -18.01 | -0.252 | -0.281 | -0.258 | **off**: decay: last 50 live signals avg -0.50R |
| failed_breakdown | 2821 | 5.09 | 42% | -0.268 | -0.268 | -13.23 | -0.263 | -0.273 | -0.287 | **off**: loses -0.27R/trade over 2821 trades |
| eod_squeeze | 819 | 1.48 | 37% | -0.299 | -0.399 | -3.45 | -0.139 | -0.458 | -0.222 | **off**: decay: last 50 live signals avg -0.24R |
| vwap_pullback | 4980 | 8.99 | 38% | -0.431 | -0.431 | -26.69 | -0.442 | -0.420 | -0.435 | **off**: decay: last 50 live signals avg -0.88R |

t above 2 means the edge is very unlikely to be luck; between 1 and 2 is promising; below 1 is noise.

## Trade filter (learned from conditions)

Tested on the most recent 30% of data it never saw: all signals -0.292R vs filtered -0.117R (2850 of 7046 kept). Filter is **OFF (did not beat taking everything)**.

Conditions that matter most (positive = helps, negative = hurts): log_price +0.22, vwap_pullback -0.13, risk_pct +0.13, orb5 -0.12, failed_breakdown -0.07, minute -0.07, orb15 -0.07, bull_flag +0.06, eod_squeeze -0.05, log_pm_rvol +0.05

## Where the money goes: edge vs trading costs

Gross R = what the setup earned before slippage/spread. Cost R = round-trip slippage as a share of the risk. A strategy only works when gross beats cost.

| Strategy | Gross R | Cost R | Net R |
|---|---|---|---|
| afternoon_hod | +0.032 | 0.245 | -0.213 |
| bull_flag | +0.053 | 0.314 | -0.261 |
| ema_bounce | +0.087 | 0.353 | -0.267 |
| eod_squeeze | +0.038 | 0.337 | -0.299 |
| failed_breakdown | +0.024 | 0.292 | -0.268 |
| hod_break | +0.048 | 0.195 | -0.148 |
| orb15 | +0.030 | 0.203 | -0.173 |
| orb5 | -0.000 | 0.200 | -0.200 |
| pm_high_break | +0.048 | 0.202 | -0.154 |
| vwap_pullback | +0.053 | 0.483 | -0.431 |

**By stock price**

| Group | Trades | Gross R | Cost R | Net R |
|---|---|---|---|---|
| under $5 | 5110 | +0.019 | 0.563 | -0.545 |
| $5-10 | 4258 | +0.055 | 0.325 | -0.270 |
| $10-20 | 5023 | +0.046 | 0.233 | -0.187 |
| $20-50 | 6204 | +0.061 | 0.246 | -0.185 |
| $50+ | 2889 | +0.073 | 0.260 | -0.186 |

**By stop width**

| Group | Trades | Gross R | Cost R | Net R |
|---|---|---|---|---|
| under 1% | 3685 | +0.125 | 0.545 | -0.420 |
| 1-2% | 7920 | +0.063 | 0.305 | -0.242 |
| 2-3% | 5361 | +0.031 | 0.280 | -0.249 |
| 3%+ | 6518 | +0.003 | 0.274 | -0.270 |

## Fixes tested: entry and exit variants

Entry: mkt = market order next bar (current), lim = limit at the signal close, good 3 minutes (no chase). Plan: h2 = half at 1R, rest 2R (current); r3 = all at 3R; tr = half at 1R, trail the rest on the 9 EMA.
Net R below uses the typical measured spread; survivors must also stay positive with the bot's slippage and the worse (75th pct) spread.

Measured quoted spreads at entry (median / 75th pct): under $5 0.46% / 0.69%, $5-10 0.23% / 0.53%, $10-20 0.24% / 0.49%, $20-50 0.24% / 0.44%, $50+ 0.21% / 0.39%. A market order pays about half the spread on the way in and half on the way out.

| Strategy | Entry | Plan | Trades | Fill rate | Gross R | Net R | t | 1st half | 2nd half |
|---|---|---|---|---|---|---|---|---|---|
| hod_break | lim | h2 | 684 | 90% | +0.006 | -0.035 | -0.88 | -0.060 | -0.010 |
| ema_bounce | lim | r3 | 5316 | 91% | +0.055 | -0.036 | -1.48 | -0.028 | -0.044 |
| pm_high_break | lim | h2 | 695 | 93% | +0.005 | -0.039 | -0.93 | -0.022 | -0.056 |
| orb15 | lim | h2 | 1390 | 91% | +0.006 | -0.039 | -1.38 | -0.047 | -0.030 |
| hod_break | lim | tr | 684 | 90% | +0.001 | -0.047 | -1.24 | -0.069 | -0.025 |
| orb15 | lim | tr | 1390 | 91% | +0.005 | -0.048 | -1.76 | -0.071 | -0.024 |
| hod_break | lim | r3 | 684 | 90% | -0.014 | -0.069 | -1.21 | -0.130 | -0.007 |
| ema_bounce | lim | h2 | 5316 | 91% | +0.004 | -0.071 | -4.56 | -0.059 | -0.082 |
| afternoon_hod | lim | h2 | 793 | 89% | -0.013 | -0.074 | -2.02 | -0.096 | -0.052 |
| pm_high_break | lim | tr | 695 | 93% | -0.020 | -0.074 | -1.9 | -0.055 | -0.092 |
| bull_flag | lim | h2 | 2265 | 90% | -0.019 | -0.082 | -3.47 | -0.089 | -0.075 |
| afternoon_hod | lim | tr | 793 | 89% | -0.015 | -0.083 | -2.33 | -0.118 | -0.049 |
| bull_flag | lim | r3 | 2265 | 90% | -0.006 | -0.084 | -2.29 | -0.132 | -0.035 |
| orb15 | lim | r3 | 1390 | 91% | -0.026 | -0.084 | -2.1 | -0.084 | -0.083 |
| hod_break | mkt | h2 | 759 | 100% | +0.016 | -0.087 | -2.29 | -0.113 | -0.061 |

**Survivors (net > +0.05R, t > 2, positive in both halves, 200+ trades): 0** (none yet)

## Path to $20/day

Current 6 accounts replayed over the backtest with every live rule (1 trade/day, price cap, on/off, filter):

| Account | $/day | Days traded | Worst day |
|---|---|---|---|
| $200 | $+0.00 | 0/554 | $0.00 |
| $250 | $+0.00 | 0/554 | $0.00 |
| $350 | $+0.00 | 0/554 | $0.00 |
| $400 | $+0.00 | 0/554 | $0.00 |
| $550 | $+0.00 | 0/554 | $0.00 |
| $1000 | $+0.00 | 0/554 | $0.00 |

**All accounts: $+0.00/day.**
The current setup does not show a positive edge after costs, so more money would only lose faster. Fix the strategy list first.
