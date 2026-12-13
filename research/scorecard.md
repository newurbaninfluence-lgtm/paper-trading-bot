# Research scorecard (2026-12-13)

Backtest: 545 trading days (2024-10-10 to 2026-12-11), 23084 signals across 2224 stocks. Same rules, fills and slippage as the live bot; candidates picked only from what was known at the open.

All signals together: -0.276R per trade, win rate 42%, t=-35.42.

## Strategies, best to worst

| Strategy | Trades | Per day | Win % | Avg R | Avg R (top 1% removed) | t | 1st half | 2nd half | With news | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| hod_break | 748 | 1.37 | 47% | -0.143 | -0.143 | -3.73 | -0.181 | -0.105 | -0.162 | **off**: loses -0.14R/trade over 748 trades |
| pm_high_break | 741 | 1.36 | 46% | -0.165 | -0.165 | -4.19 | -0.147 | -0.182 | -0.144 | **off**: loses -0.17R/trade over 741 trades |
| orb15 | 1495 | 2.74 | 46% | -0.168 | -0.168 | -6.23 | -0.184 | -0.151 | -0.157 | **off**: decay: last 50 live signals avg -0.20R |
| orb5 | 2524 | 4.63 | 44% | -0.194 | -0.194 | -9.02 | -0.185 | -0.203 | -0.214 | **off**: decay: last 50 live signals avg -0.17R |
| afternoon_hod | 873 | 1.6 | 42% | -0.212 | -0.212 | -6.32 | -0.220 | -0.205 | -0.173 | **off**: decay: last 50 live signals avg -0.39R |
| bull_flag | 2477 | 4.54 | 43% | -0.257 | -0.257 | -11.43 | -0.251 | -0.264 | -0.304 | **off**: decay: last 50 live signals avg -0.59R |
| ema_bounce | 5752 | 10.55 | 42% | -0.260 | -0.260 | -17.41 | -0.249 | -0.271 | -0.258 | **off**: decay: last 50 live signals avg -0.41R |
| failed_breakdown | 2771 | 5.08 | 42% | -0.267 | -0.267 | -13.07 | -0.253 | -0.282 | -0.289 | **off**: loses -0.27R/trade over 2771 trades |
| eod_squeeze | 807 | 1.48 | 37% | -0.305 | -0.407 | -3.49 | -0.123 | -0.486 | -0.220 | **off**: decay: last 50 live signals avg -0.27R |
| vwap_pullback | 4896 | 8.98 | 38% | -0.426 | -0.426 | -26.19 | -0.443 | -0.410 | -0.436 | **off**: decay: last 50 live signals avg -0.60R |

t above 2 means the edge is very unlikely to be luck; between 1 and 2 is promising; below 1 is noise.

## Trade filter (learned from conditions)

Tested on the most recent 30% of data it never saw: all signals -0.281R vs filtered -0.099R (2564 of 6926 kept). Filter is **OFF (did not beat taking everything)**.

Conditions that matter most (positive = helps, negative = hurts): log_price +0.21, risk_pct +0.13, vwap_pullback -0.12, orb5 -0.11, failed_breakdown -0.08, minute -0.07, orb15 -0.07, bull_flag +0.06, eod_squeeze -0.05, log_pm_rvol +0.05

## Where the money goes: edge vs trading costs

Gross R = what the setup earned before slippage/spread. Cost R = round-trip slippage as a share of the risk. A strategy only works when gross beats cost.

| Strategy | Gross R | Cost R | Net R |
|---|---|---|---|
| afternoon_hod | +0.032 | 0.244 | -0.212 |
| bull_flag | +0.055 | 0.312 | -0.257 |
| ema_bounce | +0.091 | 0.351 | -0.260 |
| eod_squeeze | +0.031 | 0.336 | -0.305 |
| failed_breakdown | +0.023 | 0.290 | -0.267 |
| hod_break | +0.052 | 0.195 | -0.143 |
| orb15 | +0.034 | 0.202 | -0.168 |
| orb5 | +0.004 | 0.198 | -0.194 |
| pm_high_break | +0.035 | 0.199 | -0.165 |
| vwap_pullback | +0.055 | 0.481 | -0.426 |

**By stock price**

| Group | Trades | Gross R | Cost R | Net R |
|---|---|---|---|---|
| under $5 | 4935 | +0.022 | 0.563 | -0.541 |
| $5-10 | 4159 | +0.053 | 0.323 | -0.270 |
| $10-20 | 4960 | +0.051 | 0.232 | -0.181 |
| $20-50 | 6151 | +0.062 | 0.246 | -0.184 |
| $50+ | 2879 | +0.072 | 0.260 | -0.188 |

**By stop width**

| Group | Trades | Gross R | Cost R | Net R |
|---|---|---|---|---|
| under 1% | 3639 | +0.127 | 0.544 | -0.417 |
| 1-2% | 7806 | +0.064 | 0.303 | -0.239 |
| 2-3% | 5258 | +0.030 | 0.277 | -0.247 |
| 3%+ | 6381 | +0.008 | 0.271 | -0.263 |

## Fixes tested: entry and exit variants

Entry: mkt = market order next bar (current), lim = limit at the signal close, good 3 minutes (no chase). Plan: h2 = half at 1R, rest 2R (current); r3 = all at 3R; tr = half at 1R, trail the rest on the 9 EMA.
Net R below uses the typical measured spread; survivors must also stay positive with the bot's slippage and the worse (75th pct) spread.

Measured quoted spreads at entry (median / 75th pct): under $5 0.46% / 0.69%, $5-10 0.23% / 0.53%, $10-20 0.24% / 0.49%, $20-50 0.24% / 0.44%, $50+ 0.21% / 0.39%. A market order pays about half the spread on the way in and half on the way out.

| Strategy | Entry | Plan | Trades | Fill rate | Gross R | Net R | t | 1st half | 2nd half |
|---|---|---|---|---|---|---|---|---|---|
| ema_bounce | lim | r3 | 5234 | 91% | +0.059 | -0.031 | -1.28 | -0.028 | -0.035 |
| hod_break | lim | h2 | 673 | 90% | +0.009 | -0.031 | -0.77 | -0.062 | -0.000 |
| orb15 | lim | h2 | 1363 | 91% | +0.009 | -0.035 | -1.25 | -0.044 | -0.027 |
| orb15 | lim | tr | 1363 | 91% | +0.009 | -0.043 | -1.57 | -0.069 | -0.018 |
| hod_break | lim | tr | 673 | 90% | +0.004 | -0.044 | -1.15 | -0.069 | -0.019 |
| pm_high_break | lim | h2 | 687 | 93% | -0.003 | -0.048 | -1.15 | -0.029 | -0.066 |
| hod_break | lim | r3 | 673 | 90% | -0.009 | -0.064 | -1.12 | -0.129 | +0.001 |
| ema_bounce | lim | h2 | 5234 | 91% | +0.009 | -0.065 | -4.16 | -0.059 | -0.072 |
| afternoon_hod | lim | h2 | 778 | 89% | -0.011 | -0.071 | -1.92 | -0.097 | -0.044 |
| orb15 | lim | r3 | 1363 | 91% | -0.018 | -0.076 | -1.88 | -0.079 | -0.072 |
| afternoon_hod | lim | tr | 778 | 89% | -0.011 | -0.079 | -2.19 | -0.121 | -0.038 |
| bull_flag | lim | r3 | 2220 | 90% | -0.002 | -0.080 | -2.15 | -0.138 | -0.021 |
| bull_flag | lim | h2 | 2220 | 90% | -0.018 | -0.081 | -3.4 | -0.088 | -0.074 |
| hod_break | mkt | h2 | 748 | 100% | +0.021 | -0.082 | -2.15 | -0.113 | -0.051 |
| orb5 | lim | h2 | 2377 | 94% | -0.045 | -0.082 | -3.73 | -0.076 | -0.089 |

**Survivors (net > +0.05R, t > 2, positive in both halves, 200+ trades): 0** (none yet)

## Path to $20/day

Current 6 accounts replayed over the backtest with every live rule (1 trade/day, price cap, on/off, filter):

| Account | $/day | Days traded | Worst day |
|---|---|---|---|
| $200 | $+0.00 | 0/545 | $0.00 |
| $250 | $+0.00 | 0/545 | $0.00 |
| $350 | $+0.00 | 0/545 | $0.00 |
| $400 | $+0.00 | 0/545 | $0.00 |
| $550 | $+0.00 | 0/545 | $0.00 |
| $1000 | $+0.00 | 0/545 | $0.00 |

**All accounts: $+0.00/day.**
The current setup does not show a positive edge after costs, so more money would only lose faster. Fix the strategy list first.
