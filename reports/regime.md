# Regime breakdown of the live variant

Variant: slow-exit v4 (paper-trading candidate). Nifty regime measured at each signal date with causal EMA50/EMA200. Descriptive analysis: nothing in the scanner is gated on it. Intervals are month-clustered bootstrap, **not** corrected for multiple comparisons.

| Regime at signal | Trades | Months | Win | Avg R (95% CI) | PF |
|---|---|---|---|---|---|
| Uptrend (above EMA50 and EMA200) | 3192 | 81 | 26% | +0.337 (+0.098..+0.593) | 1.58 |
| Pullback in uptrend (below EMA50, above EMA200) | 1167 | 64 | 26% | +0.386 (-0.064..+0.928) | 1.72 |
| Bounce in weak market (above EMA50, below EMA200) | 104 | 13 | 31% | +0.320 (-0.078..+0.994) | 1.5 |
| Downtrend (below both) | 595 | 39 | 29% | +0.437 (+0.097..+0.782) | 1.87 |

**Downtrend minus all other regimes (avg R):** +0.087 (95% CI -0.334..+0.506). The interval spans 0: this data cannot tell whether downtrends are better or worse for the live rules.
- design period only: +0.271 (CI -0.216..+0.762)
- holdout period only: -0.249 (CI -1.011..+0.553)

**Today (2026-11-27): Uptrend (above EMA50 and EMA200).** Few independent downtrend months exist in 10 years, so wide intervals are expected; a result spanning zero means "unknown", not "safe".