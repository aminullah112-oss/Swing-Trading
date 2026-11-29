# Exit/entry variant grid

Trials run: **12** (fixed in advance). Hold-out = entries from 2023-01-01. CIs are month-clustered bootstrap intervals (trades entered in the same month share market moves, so they are not independent), at Bonferroni-adjusted confidence for 12 trials (alpha = 0.05/12).

Gates: **G1** design avg R > 0 · **G2** hold-out adjusted CI lower bound > 0 · **G3** hold-out portfolio CAGR > 0.

| Variant | Trades/yr | Avg hold | Design n / avg R | Hold-out n / avg R | Hold-out adj. CI | Full PF | Full CAGR / maxDD | Hold-out portfolio CAGR / maxDD | G1 | G2 | G3 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| none/ema20/h40 | 1536 | 7.3 | 8680 / -0.029 | 5134 / 0.04 | [-0.115, 0.238] | 0.99 | -1.9% / -29.1% | 0.0% / -20.5% | ❌ | ❌ | ❌ |
| none/ema50/h40 | 871 | 13.7 | 4930 / 0.07 | 2902 / 0.245 | [-0.046, 0.637] | 1.26 | 0.6% / -19.8% | -1.7% / -15.3% | ✅ | ❌ | ❌ |
| none/ema50/h120 | 724 | 17.0 | 4159 / 0.136 | 2352 / 0.447 | [-0.009, 1.06] | 1.5 | 1.4% / -22.9% | 1.0% / -22.6% | ✅ | ❌ | ✅ |
| none/chandelier/h40 | 810 | 15.4 | 4574 / 0.039 | 2710 / 0.192 | [-0.129, 0.545] | 1.16 | 2.4% / -13.1% | 3.6% / -12.3% | ✅ | ❌ | ✅ |
| none/chandelier/h120 | 769 | 16.4 | 4357 / 0.047 | 2557 / 0.226 | [-0.137, 0.61] | 1.18 | 4.1% / -13.3% | 3.5% / -11.4% | ✅ | ❌ | ✅ |
| none/none/h120 | 348 | 42.6 | 2008 / 0.457 | 1121 / 1.208 | [0.114, 2.343] | 1.82 | 4.6% / -15.0% | 7.8% / -8.3% | ✅ | ✅ | ✅ |
| prior_high/ema20/h40 | 1135 | 8.9 | 6420 / -0.005 | 3790 / 0.103 | [-0.092, 0.355] | 1.09 | -5.8% / -46.4% | -5.2% / -23.0% | ❌ | ❌ | ❌ |
| prior_high/ema50/h40 | 678 | 16.5 | 3852 / 0.123 | 2248 / 0.371 | [0.005, 0.811] | 1.37 | 3.6% / -14.3% | 1.6% / -16.0% | ✅ | ✅ | ✅ |
| prior_high/ema50/h120 | 562 | 20.9 | 3245 / 0.205 | 1813 / 0.637 | [0.081, 1.228] | 1.64 | 7.9% / -11.1% | 7.7% / -15.7% | ✅ | ✅ | ✅ |
| prior_high/chandelier/h40 | 683 | 16.8 | 3854 / 0.042 | 2285 / 0.255 | [-0.124, 0.602] | 1.19 | 1.4% / -15.8% | 3.7% / -12.5% | ✅ | ❌ | ✅ |
| prior_high/chandelier/h120 | 652 | 18.0 | 3690 / 0.06 | 2177 / 0.289 | [-0.07, 0.658] | 1.22 | 1.8% / -17.3% | 2.9% / -16.3% | ✅ | ❌ | ✅ |
| prior_high/none/h120 | 290 | 49.7 | 1676 / 0.593 | 935 / 1.473 | [0.433, 2.679] | 1.91 | 2.9% / -15.6% | 8.8% / -9.0% | ✅ | ✅ | ✅ |

**Promising (all gates): ['none/none/h120', 'prior_high/ema50/h40', 'prior_high/ema50/h120', 'prior_high/none/h120']**

Nifty buy-and-hold since 2023-01-01: {"cagr_pct": 9.2, "max_drawdown_pct": -15.8}

_Survivorship bias flatters every row. Passing all gates would justify paper trading only._