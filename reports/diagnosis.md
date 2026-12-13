# Score diagnosis

Fixed reference configurations; see research.py docstring for caveats.

## Score diagnosis: baseline: next-open, ema20 exit, 40d

Design n=8561, hold-out n=5169.

**Does the live score predict R?** Spearman (point, month-clustered 95% CI):
- design: [-0.019, -0.047, 0.009]
- hold-out: [-0.012, -0.038, 0.018]
- hold-out top-tercile minus bottom-tercile avg R (point, CI): [0.032, -0.095, 0.163]

**Per-component bins** (live points → realised avg R). A sound score would have R rising with points in both periods.

| Component | Bin | Live pts | Design n | Design avg R | Hold-out n | Hold-out avg R |
|---|---|---|---|---|---|---|
| rsi | 0-38 | 0 | 10 | -0.381 | 12 | -0.277 |
| rsi | 38-45 | 8 | 694 | -0.061 | 489 | -0.100 |
| rsi | 45-62 | 20 | 7047 | -0.021 | 4184 | +0.029 |
| rsi | 62-70 | 13 | 700 | -0.059 | 428 | +0.314 |
| rsi | 70-76 | 4 | 110 | +0.128 | 56 | +0.372 |
| volr | 0-0.7 | 3 | 1810 | -0.044 | 1113 | +0.006 |
| volr | 0.7-1.2 | 7 | 3454 | -0.038 | 2059 | +0.066 |
| volr | 1.2-1.8 | 13 | 1809 | +0.009 | 1140 | -0.035 |
| volr | 1.8+ | 20 | 1488 | -0.019 | 857 | +0.140 |
| nrising | 1 | 3 | 8561 | -0.026 | 5169 | +0.043 |
| near52 | 0 | 0 | 872 | -0.006 | 559 | +0.173 |
| near52 | 1 | 3 | 7689 | -0.028 | 4610 | +0.028 |
| setup | PULLBACK_EMA20 | 20 | 3925 | -0.061 | 2445 | +0.008 |
| setup | PULLBACK_EMA50 | 14 | 2857 | -0.016 | 1691 | -0.043 |
| setup | COMPRESSION | 12 | 58 | -0.091 | 95 | +0.324 |
| setup | BREAKOUT_CONT | 10 | 411 | -0.056 | 191 | +0.315 |
| setup | TRENDING | 6 | 1310 | +0.070 | 747 | +0.249 |

Rank agreement between live points and realised R (design, hold-out); +1 = score is right, -1 = backwards:
- rsi: (0.4, 0.3)
- volr: (0.8, 0.4)
- setup: (-0.5, -0.5)

**Learned additive score** (bin means from the design period only, shrunk toward 0), evaluated on the hold-out:
- Spearman: [-0.066, -0.102, -0.031]
- top minus bottom tercile avg R: [0.056, -0.097, 0.207]

Compare with the live score above. If the learned score's CI also spans 0, no component of the score carries a dependable signal and the ranking should be dropped rather than refitted.

## Score diagnosis: slow exit: next-open, chandelier(3 ATR), 120d

Design n=4311, hold-out n=2578.

**Does the live score predict R?** Spearman (point, month-clustered 95% CI):
- design: [0.011, -0.023, 0.047]
- hold-out: [-0.0, -0.037, 0.039]
- hold-out top-tercile minus bottom-tercile avg R (point, CI): [0.029, -0.191, 0.255]

**Per-component bins** (live points → realised avg R). A sound score would have R rising with points in both periods.

| Component | Bin | Live pts | Design n | Design avg R | Hold-out n | Hold-out avg R |
|---|---|---|---|---|---|---|
| rsi | 0-38 | 0 | 10 | -0.638 | 9 | -0.712 |
| rsi | 38-45 | 8 | 440 | +0.032 | 279 | +0.225 |
| rsi | 45-62 | 20 | 3190 | +0.075 | 1911 | +0.191 |
| rsi | 62-70 | 13 | 580 | +0.002 | 334 | +0.467 |
| rsi | 70-76 | 4 | 91 | -0.353 | 45 | +0.580 |
| volr | 0-0.7 | 3 | 764 | +0.019 | 490 | +0.210 |
| volr | 0.7-1.2 | 7 | 1700 | +0.076 | 1013 | +0.233 |
| volr | 1.2-1.8 | 13 | 1017 | +0.017 | 609 | +0.214 |
| volr | 1.8+ | 20 | 830 | +0.068 | 466 | +0.287 |
| nrising | 1 | 3 | 4311 | +0.050 | 2578 | +0.234 |
| near52 | 0 | 0 | 439 | +0.167 | 225 | +0.101 |
| near52 | 1 | 3 | 3872 | +0.037 | 2353 | +0.246 |
| setup | PULLBACK_EMA20 | 20 | 2068 | +0.047 | 1356 | +0.209 |
| setup | PULLBACK_EMA50 | 14 | 1128 | +0.072 | 621 | +0.151 |
| setup | COMPRESSION | 12 | 35 | -0.021 | 65 | +0.145 |
| setup | BREAKOUT_CONT | 10 | 287 | -0.014 | 139 | +0.470 |
| setup | TRENDING | 6 | 793 | +0.054 | 397 | +0.381 |

Rank agreement between live points and realised R (design, hold-out); +1 = score is right, -1 = backwards:
- rsi: (0.9, 0.1)
- volr: (0.0, 0.8)
- setup: (0.1, -0.5)

**Learned additive score** (bin means from the design period only, shrunk toward 0), evaluated on the hold-out:
- Spearman: [-0.03, -0.069, 0.009]
- top minus bottom tercile avg R: [-0.217, -0.451, 0.036]

Compare with the live score above. If the learned score's CI also spans 0, no component of the score carries a dependable signal and the ranking should be dropped rather than refitted.
