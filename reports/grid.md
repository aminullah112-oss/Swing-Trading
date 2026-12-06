# Exit/entry variant grid

Trials run: **12** (fixed in advance). Hold-out = entries from 2023-01-01. CIs are month-clustered bootstrap intervals (trades entered in the same month share market moves, so they are not independent), at Bonferroni-adjusted confidence for 12 trials (alpha = 0.05/12).

Gates: **G1** design avg R > 0 · **G2** hold-out adjusted CI lower bound > 0 · **G3** hold-out portfolio CAGR > 0.

| Variant | Trades/yr | Avg hold | Design n / avg R | Hold-out n / avg R | Hold-out adj. CI | Full PF | Full CAGR / maxDD | Hold-out portfolio CAGR / maxDD | G1 | G2 | G3 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| none/ema20/h40 | 1531 | 7.3 | 8619 / -0.026 | 5148 / 0.042 | [-0.108, 0.236] | 1.0 | -2.5% / -26.2% | 0.6% / -20.5% | ❌ | ❌ | ✅ |
| none/ema50/h40 | 867 | 13.8 | 4882 / 0.078 | 2913 / 0.249 | [-0.041, 0.668] | 1.27 | 1.3% / -16.5% | -1.5% / -15.3% | ✅ | ❌ | ❌ |
| none/ema50/h120 | 721 | 17.1 | 4120 / 0.144 | 2362 / 0.451 | [0.036, 1.036] | 1.51 | 1.2% / -12.8% | 1.3% / -22.6% | ✅ | ✅ | ✅ |
| none/chandelier/h40 | 806 | 15.4 | 4527 / 0.048 | 2722 / 0.196 | [-0.114, 0.549] | 1.17 | 2.7% / -13.8% | 4.1% / -12.3% | ✅ | ❌ | ✅ |
| none/chandelier/h120 | 765 | 16.5 | 4314 / 0.057 | 2569 / 0.229 | [-0.104, 0.629] | 1.2 | 4.3% / -13.2% | 4.1% / -11.4% | ✅ | ❌ | ✅ |
| none/none/h120 | 345 | 42.9 | 1973 / 0.489 | 1130 / 1.21 | [0.268, 2.344] | 1.85 | 3.5% / -14.8% | 8.0% / -8.3% | ✅ | ✅ | ✅ |
| prior_high/ema20/h40 | 1134 | 8.9 | 6394 / -0.003 | 3801 / 0.105 | [-0.097, 0.329] | 1.09 | -5.5% / -44.7% | -4.7% / -23.0% | ❌ | ❌ | ❌ |
| prior_high/ema50/h40 | 677 | 16.5 | 3832 / 0.127 | 2259 / 0.375 | [-0.009, 0.771] | 1.38 | 3.8% / -15.9% | 4.4% / -12.1% | ✅ | ❌ | ✅ |
| prior_high/ema50/h120 | 562 | 20.9 | 3228 / 0.211 | 1823 / 0.641 | [0.096, 1.303] | 1.66 | 6.8% / -14.1% | 8.0% / -15.7% | ✅ | ✅ | ✅ |
| prior_high/chandelier/h40 | 682 | 16.8 | 3837 / 0.046 | 2297 / 0.257 | [-0.103, 0.611] | 1.19 | -0.6% / -21.6% | 4.4% / -12.5% | ✅ | ❌ | ✅ |
| prior_high/chandelier/h120 | 652 | 18.0 | 3674 / 0.065 | 2189 / 0.292 | [-0.092, 0.67] | 1.23 | 0.2% / -21.4% | 3.4% / -16.3% | ✅ | ❌ | ✅ |
| prior_high/none/h120 | 289 | 49.8 | 1658 / 0.615 | 945 / 1.471 | [0.498, 2.65] | 1.94 | 3.6% / -15.5% | 9.1% / -9.0% | ✅ | ✅ | ✅ |

**Promising (all gates): ['none/ema50/h120', 'none/none/h120', 'prior_high/ema50/h120', 'prior_high/none/h120']**

Nifty buy-and-hold since 2023-01-01: {"cagr_pct": 9.2, "max_drawdown_pct": -15.8}

_Survivorship bias flatters every row. Passing all gates would justify paper trading only._