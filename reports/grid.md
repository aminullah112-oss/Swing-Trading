# Exit/entry variant grid

Trials run: **12** (fixed in advance). Hold-out = entries from 2023-01-01. CIs are month-clustered bootstrap intervals (trades entered in the same month share market moves, so they are not independent), at Bonferroni-adjusted confidence for 12 trials (alpha = 0.05/12).

Gates: **G1** design avg R > 0 · **G2** hold-out adjusted CI lower bound > 0 · **G3** hold-out portfolio CAGR > 0.

| Variant | Trades/yr | Avg hold | Design n / avg R | Hold-out n / avg R | Hold-out adj. CI | Full PF | Full CAGR / maxDD | Hold-out portfolio CAGR / maxDD | G1 | G2 | G3 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| none/ema20/h40 | 1527 | 7.3 | 8561 / -0.026 | 5169 / 0.043 | [-0.106, 0.237] | 1.0 | -1.8% / -26.4% | 0.9% / -20.5% | ❌ | ❌ | ✅ |
| none/ema50/h40 | 866 | 13.7 | 4862 / 0.072 | 2925 / 0.252 | [-0.033, 0.672] | 1.27 | 1.7% / -20.3% | -1.1% / -15.3% | ✅ | ❌ | ❌ |
| none/ema50/h120 | 721 | 17.1 | 4108 / 0.14 | 2373 / 0.455 | [0.042, 1.038] | 1.51 | 1.5% / -15.3% | 1.6% / -22.6% | ✅ | ✅ | ✅ |
| none/chandelier/h40 | 807 | 15.4 | 4522 / 0.042 | 2732 / 0.2 | [-0.112, 0.552] | 1.16 | 2.6% / -24.0% | 4.3% / -12.3% | ✅ | ❌ | ✅ |
| none/chandelier/h120 | 766 | 16.4 | 4311 / 0.05 | 2578 / 0.234 | [-0.103, 0.632] | 1.19 | 4.8% / -13.2% | 4.4% / -11.4% | ✅ | ❌ | ✅ |
| none/none/h120 | 347 | 42.5 | 1984 / 0.465 | 1137 / 1.218 | [0.281, 2.244] | 1.84 | 5.1% / -13.8% | 8.6% / -8.3% | ✅ | ✅ | ✅ |
| prior_high/ema20/h40 | 1129 | 8.9 | 6338 / -0.002 | 3820 / 0.106 | [-0.089, 0.332] | 1.1 | -5.7% / -46.4% | -4.6% / -23.0% | ❌ | ❌ | ❌ |
| prior_high/ema50/h40 | 676 | 16.5 | 3811 / 0.123 | 2271 / 0.377 | [-0.005, 0.773] | 1.37 | 3.6% / -14.5% | 3.9% / -12.4% | ✅ | ❌ | ✅ |
| prior_high/ema50/h120 | 561 | 20.9 | 3209 / 0.21 | 1836 / 0.642 | [0.125, 1.301] | 1.66 | 6.2% / -14.9% | 8.3% / -14.8% | ✅ | ✅ | ✅ |
| prior_high/chandelier/h40 | 681 | 16.8 | 3816 / 0.046 | 2307 / 0.262 | [-0.092, 0.603] | 1.2 | -0.6% / -25.2% | 4.6% / -12.5% | ✅ | ❌ | ✅ |
| prior_high/chandelier/h120 | 651 | 18.0 | 3654 / 0.065 | 2199 / 0.297 | [-0.093, 0.663] | 1.24 | 2.7% / -14.6% | 3.7% / -16.3% | ✅ | ❌ | ✅ |
| prior_high/none/h120 | 290 | 49.5 | 1660 / 0.597 | 951 / 1.48 | [0.513, 2.711] | 1.93 | 3.0% / -16.9% | 9.2% / -9.0% | ✅ | ✅ | ✅ |

**Promising (all gates): ['none/ema50/h120', 'none/none/h120', 'prior_high/ema50/h120', 'prior_high/none/h120']**

Nifty buy-and-hold since 2023-01-01: {"cagr_pct": 9.4, "max_drawdown_pct": -15.8}

_Survivorship bias flatters every row. Passing all gates would justify paper trading only._