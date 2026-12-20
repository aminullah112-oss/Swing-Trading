# Exit/entry variant grid

Trials run: **12** (fixed in advance). Hold-out = entries from 2023-01-01. CIs are month-clustered bootstrap intervals (trades entered in the same month share market moves, so they are not independent), at Bonferroni-adjusted confidence for 12 trials (alpha = 0.05/12).

Gates: **G1** design avg R > 0 · **G2** hold-out adjusted CI lower bound > 0 · **G3** hold-out portfolio CAGR > 0.

| Variant | Trades/yr | Avg hold | Design n / avg R | Hold-out n / avg R | Hold-out adj. CI | Full PF | Full CAGR / maxDD | Hold-out portfolio CAGR / maxDD | G1 | G2 | G3 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| none/ema20/h40 | 1523 | 7.3 | 8507 / -0.027 | 5189 / 0.043 | [-0.107, 0.236] | 1.0 | -3.5% / -29.0% | 0.9% / -20.5% | ❌ | ❌ | ✅ |
| none/ema50/h40 | 863 | 13.8 | 4831 / 0.067 | 2934 / 0.251 | [-0.036, 0.672] | 1.26 | 1.3% / -20.6% | -1.1% / -15.3% | ✅ | ❌ | ❌ |
| none/ema50/h120 | 718 | 17.1 | 4079 / 0.136 | 2381 / 0.452 | [0.041, 1.032] | 1.5 | 1.5% / -20.3% | 1.6% / -22.6% | ✅ | ✅ | ✅ |
| none/chandelier/h40 | 805 | 15.4 | 4499 / 0.038 | 2743 / 0.2 | [-0.116, 0.554] | 1.16 | 3.9% / -14.6% | 4.3% / -12.3% | ✅ | ❌ | ✅ |
| none/chandelier/h120 | 764 | 16.4 | 4287 / 0.047 | 2588 / 0.233 | [-0.102, 0.632] | 1.19 | 4.5% / -11.3% | 4.4% / -11.4% | ✅ | ❌ | ✅ |
| none/none/h120 | 347 | 42.4 | 1982 / 0.459 | 1141 / 1.21 | [0.281, 2.254] | 1.83 | 3.7% / -14.1% | 8.7% / -8.3% | ✅ | ✅ | ✅ |
| prior_high/ema20/h40 | 1127 | 8.9 | 6303 / -0.004 | 3834 / 0.106 | [-0.092, 0.336] | 1.09 | -4.8% / -42.1% | -4.6% / -23.0% | ❌ | ❌ | ❌ |
| prior_high/ema50/h40 | 675 | 16.5 | 3797 / 0.116 | 2276 / 0.378 | [0.021, 0.781] | 1.37 | 4.5% / -13.6% | 2.3% / -16.0% | ✅ | ✅ | ✅ |
| prior_high/ema50/h120 | 560 | 20.9 | 3198 / 0.203 | 1839 / 0.641 | [0.096, 1.308] | 1.65 | 3.4% / -16.8% | 8.3% / -14.8% | ✅ | ✅ | ✅ |
| prior_high/chandelier/h40 | 680 | 16.8 | 3803 / 0.04 | 2315 / 0.263 | [-0.126, 0.597] | 1.19 | 0.7% / -18.7% | 4.7% / -12.5% | ✅ | ❌ | ✅ |
| prior_high/chandelier/h120 | 650 | 18.0 | 3641 / 0.059 | 2205 / 0.298 | [-0.082, 0.664] | 1.23 | 2.9% / -16.9% | 3.3% / -16.3% | ✅ | ❌ | ✅ |
| prior_high/none/h120 | 291 | 49.3 | 1658 / 0.592 | 955 / 1.47 | [0.541, 2.684] | 1.92 | 5.2% / -12.9% | 9.0% / -9.0% | ✅ | ✅ | ✅ |

**Promising (all gates): ['none/ema50/h120', 'none/none/h120', 'prior_high/ema50/h40', 'prior_high/ema50/h120', 'prior_high/none/h120']**

Nifty buy-and-hold since 2023-01-01: {"cagr_pct": 9.1, "max_drawdown_pct": -15.8}

_Survivorship bias flatters every row. Passing all gates would justify paper trading only._