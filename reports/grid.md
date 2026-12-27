# Exit/entry variant grid

Trials run: **12** (fixed in advance). Hold-out = entries from 2023-01-01. CIs are month-clustered bootstrap intervals (trades entered in the same month share market moves, so they are not independent), at Bonferroni-adjusted confidence for 12 trials (alpha = 0.05/12).

Gates: **G1** design avg R > 0 · **G2** hold-out adjusted CI lower bound > 0 · **G3** hold-out portfolio CAGR > 0.

| Variant | Trades/yr | Avg hold | Design n / avg R | Hold-out n / avg R | Hold-out adj. CI | Full PF | Full CAGR / maxDD | Hold-out portfolio CAGR / maxDD | G1 | G2 | G3 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| none/ema20/h40 | 1525 | 7.3 | 8493 / -0.03 | 5212 / 0.04 | [-0.109, 0.238] | 0.99 | -3.2% / -29.6% | 0.8% / -20.2% | ❌ | ❌ | ✅ |
| none/ema50/h40 | 867 | 13.7 | 4838 / 0.062 | 2951 / 0.242 | [-0.044, 0.661] | 1.25 | 2.4% / -21.1% | 0.0% / -15.3% | ✅ | ❌ | ❌ |
| none/ema50/h120 | 722 | 17.0 | 4090 / 0.129 | 2397 / 0.441 | [0.03, 1.027] | 1.48 | 0.9% / -19.3% | 4.3% / -15.0% | ✅ | ✅ | ✅ |
| none/chandelier/h40 | 807 | 15.3 | 4496 / 0.034 | 2754 / 0.191 | [-0.118, 0.545] | 1.15 | 2.4% / -14.8% | 4.3% / -11.3% | ✅ | ❌ | ✅ |
| none/chandelier/h120 | 766 | 16.4 | 4283 / 0.044 | 2599 / 0.224 | [-0.107, 0.623] | 1.18 | 5.3% / -12.2% | 3.7% / -11.1% | ✅ | ❌ | ✅ |
| none/none/h120 | 351 | 41.9 | 2002 / 0.437 | 1152 / 1.181 | [0.265, 2.221] | 1.8 | 5.5% / -15.0% | 8.4% / -8.3% | ✅ | ✅ | ✅ |
| prior_high/ema20/h40 | 1129 | 8.9 | 6296 / -0.011 | 3848 / 0.101 | [-0.096, 0.329] | 1.08 | -5.3% / -43.2% | -4.3% / -21.7% | ❌ | ❌ | ❌ |
| prior_high/ema50/h40 | 678 | 16.4 | 3803 / 0.106 | 2287 / 0.366 | [-0.001, 0.768] | 1.35 | 5.4% / -16.5% | 3.5% / -12.5% | ✅ | ❌ | ✅ |
| prior_high/ema50/h120 | 563 | 20.8 | 3208 / 0.189 | 1850 / 0.628 | [0.093, 1.301] | 1.62 | 6.0% / -11.5% | 9.0% / -15.7% | ✅ | ✅ | ✅ |
| prior_high/chandelier/h40 | 681 | 16.8 | 3799 / 0.031 | 2321 / 0.254 | [-0.133, 0.583] | 1.18 | -0.7% / -23.3% | 3.2% / -12.1% | ✅ | ❌ | ✅ |
| prior_high/chandelier/h120 | 651 | 17.9 | 3636 / 0.05 | 2211 / 0.289 | [-0.088, 0.658] | 1.22 | 1.8% / -15.8% | 4.0% / -14.4% | ✅ | ❌ | ✅ |
| prior_high/none/h120 | 294 | 48.7 | 1678 / 0.553 | 961 / 1.442 | [0.518, 2.621] | 1.88 | 1.0% / -18.5% | 7.2% / -9.2% | ✅ | ✅ | ✅ |

**Promising (all gates): ['none/ema50/h120', 'none/none/h120', 'prior_high/ema50/h120', 'prior_high/none/h120']**

Nifty buy-and-hold since 2023-01-01: {"cagr_pct": 8.6, "max_drawdown_pct": -15.8}

_Survivorship bias flatters every row. Passing all gates would justify paper trading only._