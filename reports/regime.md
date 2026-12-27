# Regime breakdown of the live variant

Variant: slow-exit v4 (paper-trading candidate). Nifty regime measured at each signal date with causal EMA50/EMA200. Descriptive analysis: nothing in the scanner is gated on it. Intervals are month-clustered bootstrap, **not** corrected for multiple comparisons.

| Regime at signal | Trades | Months | Win | Avg R (95% CI) | PF |
|---|---|---|---|---|---|
| Uptrend (above EMA50 and EMA200) | 3225 | 81 | 26% | +0.312 (+0.069..+0.591) | 1.53 |
| Pullback in uptrend (below EMA50, above EMA200) | 1136 | 63 | 25% | +0.395 (-0.061..+0.952) | 1.73 |
| Bounce in weak market (above EMA50, below EMA200) | 103 | 13 | 31% | +0.414 (-0.025..+1.163) | 1.65 |
| Downtrend (below both) | 594 | 39 | 29% | +0.454 (+0.104..+0.806) | 1.9 |

**Downtrend minus all other regimes (avg R):** +0.118 (95% CI -0.324..+0.559). The interval spans 0: this data cannot tell whether downtrends are better or worse for the live rules.
- design period only: +0.284 (CI -0.200..+0.785)
- holdout period only: -0.183 (CI -0.944..+0.608)

**Today (2026-12-24): Uptrend (above EMA50 and EMA200).** Few independent downtrend months exist in 10 years, so wide intervals are expected; a result spanning zero means "unknown", not "safe".