# Score diagnosis

Fixed reference configurations; see research.py docstring for caveats.

## Score diagnosis: baseline: next-open, ema20 exit, 40d

Design n=8507, hold-out n=5189.

**Does the live score predict R?** Spearman (point, month-clustered 95% CI):
- design: [-0.021, -0.049, 0.006]
- hold-out: [-0.014, -0.039, 0.015]
- hold-out top-tercile minus bottom-tercile avg R (point, CI): [0.029, -0.098, 0.158]

**Per-component bins** (live points → realised avg R). A sound score would have R rising with points in both periods.

| Component | Bin | Live pts | Design n | Design avg R | Hold-out n | Hold-out avg R |
|---|---|---|---|---|---|---|
| rsi | 0-38 | 0 | 9 | -0.366 | 12 | -0.277 |
| rsi | 38-45 | 8 | 693 | -0.061 | 491 | -0.100 |
| rsi | 45-62 | 20 | 6982 | -0.022 | 4201 | +0.029 |
| rsi | 62-70 | 13 | 712 | -0.064 | 429 | +0.309 |
| rsi | 70-76 | 4 | 111 | +0.126 | 56 | +0.400 |
| volr | 0-0.7 | 3 | 1790 | -0.039 | 1117 | +0.005 |
| volr | 0.7-1.2 | 7 | 3433 | -0.044 | 2066 | +0.067 |
| volr | 1.2-1.8 | 13 | 1808 | +0.008 | 1144 | -0.033 |
| volr | 1.8+ | 20 | 1476 | -0.018 | 862 | +0.136 |
| nrising | 1 | 3 | 8507 | -0.027 | 5189 | +0.043 |
| near52 | 0 | 0 | 871 | -0.003 | 559 | +0.177 |
| near52 | 1 | 3 | 7636 | -0.030 | 4630 | +0.027 |
| setup | PULLBACK_EMA20 | 20 | 3878 | -0.065 | 2452 | +0.009 |
| setup | PULLBACK_EMA50 | 14 | 2843 | -0.021 | 1698 | -0.044 |
| setup | COMPRESSION | 12 | 58 | -0.085 | 96 | +0.328 |
| setup | BREAKOUT_CONT | 10 | 416 | -0.041 | 192 | +0.318 |
| setup | TRENDING | 6 | 1312 | +0.077 | 751 | +0.246 |

Rank agreement between live points and realised R (design, hold-out); +1 = score is right, -1 = backwards:
- rsi: (0.3, 0.3)
- volr: (0.6, 0.4)
- setup: (-0.5, -0.5)

**Learned additive score** (bin means from the design period only, shrunk toward 0), evaluated on the hold-out:
- Spearman: [-0.064, -0.098, -0.03]
- top minus bottom tercile avg R: [0.082, -0.08, 0.251]

Compare with the live score above. If the learned score's CI also spans 0, no component of the score carries a dependable signal and the ranking should be dropped rather than refitted.

## Score diagnosis: slow exit: next-open, chandelier(3 ATR), 120d

Design n=4287, hold-out n=2588.

**Does the live score predict R?** Spearman (point, month-clustered 95% CI):
- design: [0.009, -0.026, 0.045]
- hold-out: [-0.002, -0.038, 0.035]
- hold-out top-tercile minus bottom-tercile avg R (point, CI): [0.029, -0.187, 0.264]

**Per-component bins** (live points → realised avg R). A sound score would have R rising with points in both periods.

| Component | Bin | Live pts | Design n | Design avg R | Hold-out n | Hold-out avg R |
|---|---|---|---|---|---|---|
| rsi | 0-38 | 0 | 10 | -0.638 | 9 | -0.712 |
| rsi | 38-45 | 8 | 435 | +0.037 | 280 | +0.214 |
| rsi | 45-62 | 20 | 3159 | +0.073 | 1919 | +0.190 |
| rsi | 62-70 | 13 | 591 | -0.008 | 335 | +0.465 |
| rsi | 70-76 | 4 | 92 | -0.356 | 45 | +0.606 |
| volr | 0-0.7 | 3 | 747 | +0.007 | 493 | +0.214 |
| volr | 0.7-1.2 | 7 | 1697 | +0.070 | 1016 | +0.232 |
| volr | 1.2-1.8 | 13 | 1015 | +0.021 | 611 | +0.209 |
| volr | 1.8+ | 20 | 828 | +0.070 | 468 | +0.284 |
| nrising | 1 | 3 | 4287 | +0.047 | 2588 | +0.233 |
| near52 | 0 | 0 | 439 | +0.176 | 225 | +0.104 |
| near52 | 1 | 3 | 3848 | +0.032 | 2363 | +0.245 |
| setup | PULLBACK_EMA20 | 20 | 2046 | +0.041 | 1361 | +0.209 |
| setup | PULLBACK_EMA50 | 14 | 1118 | +0.052 | 623 | +0.145 |
| setup | COMPRESSION | 12 | 35 | -0.014 | 66 | +0.154 |
| setup | BREAKOUT_CONT | 10 | 292 | +0.003 | 140 | +0.477 |
| setup | TRENDING | 6 | 796 | +0.075 | 398 | +0.378 |

Rank agreement between live points and realised R (design, hold-out); +1 = score is right, -1 = backwards:
- rsi: (0.9, 0.1)
- volr: (0.4, 0.4)
- setup: (-0.2, -0.6)

**Learned additive score** (bin means from the design period only, shrunk toward 0), evaluated on the hold-out:
- Spearman: [-0.016, -0.05, 0.018]
- top minus bottom tercile avg R: [-0.159, -0.377, 0.068]

Compare with the live score above. If the learned score's CI also spans 0, no component of the score carries a dependable signal and the ranking should be dropped rather than refitted.
