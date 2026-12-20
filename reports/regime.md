# Regime breakdown of the live variant

Variant: slow-exit v4 (paper-trading candidate). Nifty regime measured at each signal date with causal EMA50/EMA200. Descriptive analysis: nothing in the scanner is gated on it. Intervals are month-clustered bootstrap, **not** corrected for multiple comparisons.

| Regime at signal | Trades | Months | Win | Avg R (95% CI) | PF |
|---|---|---|---|---|---|
| Uptrend (above EMA50 and EMA200) | 3210 | 81 | 26% | +0.330 (+0.092..+0.590) | 1.57 |
| Pullback in uptrend (below EMA50, above EMA200) | 1130 | 63 | 25% | +0.402 (-0.056..+0.960) | 1.74 |
| Bounce in weak market (above EMA50, below EMA200) | 104 | 13 | 31% | +0.354 (-0.064..+1.080) | 1.55 |
| Downtrend (below both) | 593 | 39 | 29% | +0.466 (+0.109..+0.830) | 1.93 |

**Downtrend minus all other regimes (avg R):** +0.117 (95% CI -0.314..+0.582). The interval spans 0: this data cannot tell whether downtrends are better or worse for the live rules.
- design period only: +0.277 (CI -0.221..+0.769)
- holdout period only: -0.175 (CI -0.946..+0.625)

**Today (2026-12-18): Uptrend (above EMA50 and EMA200).** Few independent downtrend months exist in 10 years, so wide intervals are expected; a result spanning zero means "unknown", not "safe".