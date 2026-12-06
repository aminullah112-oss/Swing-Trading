# Regime breakdown of the live variant

Variant: slow-exit v4 (paper-trading candidate). Nifty regime measured at each signal date with causal EMA50/EMA200. Descriptive analysis: nothing in the scanner is gated on it. Intervals are month-clustered bootstrap, **not** corrected for multiple comparisons.

| Regime at signal | Trades | Months | Win | Avg R (95% CI) | PF |
|---|---|---|---|---|---|
| Uptrend (above EMA50 and EMA200) | 3158 | 81 | 26% | +0.343 (+0.098..+0.608) | 1.6 |
| Pullback in uptrend (below EMA50, above EMA200) | 1193 | 64 | 26% | +0.383 (-0.060..+0.911) | 1.72 |
| Bounce in weak market (above EMA50, below EMA200) | 104 | 13 | 31% | +0.337 (-0.068..+1.025) | 1.52 |
| Downtrend (below both) | 596 | 39 | 29% | +0.461 (+0.111..+0.820) | 1.92 |

**Downtrend minus all other regimes (avg R):** +0.107 (95% CI -0.313..+0.543). The interval spans 0: this data cannot tell whether downtrends are better or worse for the live rules.
- design period only: +0.273 (CI -0.217..+0.756)
- holdout period only: -0.198 (CI -0.984..+0.584)

**Today (2026-12-04): Uptrend (above EMA50 and EMA200).** Few independent downtrend months exist in 10 years, so wide intervals are expected; a result spanning zero means "unknown", not "safe".