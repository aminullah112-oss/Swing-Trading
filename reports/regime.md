# Regime breakdown of the live variant

Variant: slow-exit v4 (paper-trading candidate). Nifty regime measured at each signal date with causal EMA50/EMA200. Descriptive analysis: nothing in the scanner is gated on it. Intervals are month-clustered bootstrap, **not** corrected for multiple comparisons.

| Regime at signal | Trades | Months | Win | Avg R (95% CI) | PF |
|---|---|---|---|---|---|
| Uptrend (above EMA50 and EMA200) | 3209 | 81 | 27% | +0.335 (+0.092..+0.596) | 1.58 |
| Pullback in uptrend (below EMA50, above EMA200) | 1137 | 64 | 26% | +0.403 (-0.059..+0.959) | 1.75 |
| Bounce in weak market (above EMA50, below EMA200) | 105 | 13 | 30% | +0.348 (-0.063..+1.042) | 1.54 |
| Downtrend (below both) | 594 | 39 | 29% | +0.475 (+0.121..+0.831) | 1.95 |

**Downtrend minus all other regimes (avg R):** +0.122 (95% CI -0.307..+0.586). The interval spans 0: this data cannot tell whether downtrends are better or worse for the live rules.
- design period only: +0.277 (CI -0.207..+0.769)
- holdout period only: -0.165 (CI -0.960..+0.631)

**Today (2026-12-11): Uptrend (above EMA50 and EMA200).** Few independent downtrend months exist in 10 years, so wide intervals are expected; a result spanning zero means "unknown", not "safe".