# Score diagnosis

Fixed reference configurations; see research.py docstring for caveats.

## Score diagnosis: baseline: next-open, ema20 exit, 40d

Design n=8493, hold-out n=5212.

**Does the live score predict R?** Spearman (point, month-clustered 95% CI):
- design: [-0.019, -0.046, 0.008]
- hold-out: [-0.014, -0.04, 0.012]
- hold-out top-tercile minus bottom-tercile avg R (point, CI): [0.027, -0.103, 0.158]

**Per-component bins** (live points → realised avg R). A sound score would have R rising with points in both periods.

| Component | Bin | Live pts | Design n | Design avg R | Hold-out n | Hold-out avg R |
|---|---|---|---|---|---|---|
| rsi | 0-38 | 0 | 9 | -0.366 | 12 | -0.277 |
| rsi | 38-45 | 8 | 686 | -0.063 | 493 | -0.101 |
| rsi | 45-62 | 20 | 6981 | -0.024 | 4222 | +0.026 |
| rsi | 62-70 | 13 | 703 | -0.077 | 429 | +0.302 |
| rsi | 70-76 | 4 | 114 | +0.118 | 56 | +0.382 |
| volr | 0-0.7 | 3 | 1799 | -0.036 | 1125 | +0.004 |
| volr | 0.7-1.2 | 7 | 3422 | -0.046 | 2075 | +0.065 |
| volr | 1.2-1.8 | 13 | 1799 | -0.000 | 1147 | -0.038 |
| volr | 1.8+ | 20 | 1473 | -0.024 | 865 | +0.128 |
| nrising | 1 | 3 | 8493 | -0.030 | 5212 | +0.040 |
| near52 | 0 | 0 | 862 | -0.009 | 560 | +0.175 |
| near52 | 1 | 3 | 7631 | -0.033 | 4652 | +0.023 |
| setup | PULLBACK_EMA20 | 20 | 3903 | -0.066 | 2466 | +0.006 |
| setup | PULLBACK_EMA50 | 14 | 2818 | -0.019 | 1707 | -0.045 |
| setup | COMPRESSION | 12 | 57 | -0.098 | 96 | +0.319 |
| setup | BREAKOUT_CONT | 10 | 415 | -0.066 | 192 | +0.293 |
| setup | TRENDING | 6 | 1300 | +0.068 | 751 | +0.241 |

Rank agreement between live points and realised R (design, hold-out); +1 = score is right, -1 = backwards:
- rsi: (0.3, 0.3)
- volr: (0.6, 0.4)
- setup: (-0.5, -0.5)

**Learned additive score** (bin means from the design period only, shrunk toward 0), evaluated on the hold-out:
- Spearman: [-0.061, -0.096, -0.026]
- top minus bottom tercile avg R: [0.07, -0.098, 0.235]

Compare with the live score above. If the learned score's CI also spans 0, no component of the score carries a dependable signal and the ranking should be dropped rather than refitted.

## Score diagnosis: slow exit: next-open, chandelier(3 ATR), 120d

Design n=4283, hold-out n=2599.

**Does the live score predict R?** Spearman (point, month-clustered 95% CI):
- design: [0.006, -0.03, 0.042]
- hold-out: [-0.004, -0.039, 0.032]
- hold-out top-tercile minus bottom-tercile avg R (point, CI): [0.02, -0.199, 0.25]

**Per-component bins** (live points → realised avg R). A sound score would have R rising with points in both periods.

| Component | Bin | Live pts | Design n | Design avg R | Hold-out n | Hold-out avg R |
|---|---|---|---|---|---|---|
| rsi | 0-38 | 0 | 10 | -0.638 | 9 | -0.712 |
| rsi | 38-45 | 8 | 437 | +0.045 | 282 | +0.213 |
| rsi | 45-62 | 20 | 3160 | +0.068 | 1928 | +0.181 |
| rsi | 62-70 | 13 | 581 | -0.005 | 335 | +0.459 |
| rsi | 70-76 | 4 | 95 | -0.380 | 45 | +0.584 |
| volr | 0-0.7 | 3 | 754 | +0.031 | 496 | +0.201 |
| volr | 0.7-1.2 | 7 | 1686 | +0.065 | 1020 | +0.225 |
| volr | 1.2-1.8 | 13 | 1014 | +0.011 | 613 | +0.205 |
| volr | 1.8+ | 20 | 829 | +0.053 | 470 | +0.271 |
| nrising | 1 | 3 | 4283 | +0.044 | 2599 | +0.224 |
| near52 | 0 | 0 | 436 | +0.167 | 226 | +0.102 |
| near52 | 1 | 3 | 3847 | +0.030 | 2373 | +0.236 |
| setup | PULLBACK_EMA20 | 20 | 2075 | +0.035 | 1367 | +0.197 |
| setup | PULLBACK_EMA50 | 14 | 1101 | +0.060 | 628 | +0.142 |
| setup | COMPRESSION | 12 | 33 | +0.018 | 66 | +0.141 |
| setup | BREAKOUT_CONT | 10 | 290 | -0.039 | 140 | +0.460 |
| setup | TRENDING | 6 | 784 | +0.078 | 398 | +0.375 |

Rank agreement between live points and realised R (design, hold-out); +1 = score is right, -1 = backwards:
- rsi: (0.9, 0.1)
- volr: (0.0, 0.8)
- setup: (-0.1, -0.5)

**Learned additive score** (bin means from the design period only, shrunk toward 0), evaluated on the hold-out:
- Spearman: [-0.016, -0.049, 0.018]
- top minus bottom tercile avg R: [-0.156, -0.344, 0.037]

Compare with the live score above. If the learned score's CI also spans 0, no component of the score carries a dependable signal and the ranking should be dropped rather than refitted.
