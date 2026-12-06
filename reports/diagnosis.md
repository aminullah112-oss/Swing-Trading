# Score diagnosis

Fixed reference configurations; see research.py docstring for caveats.

## Score diagnosis: baseline: next-open, ema20 exit, 40d

Design n=8619, hold-out n=5148.

**Does the live score predict R?** Spearman (point, month-clustered 95% CI):
- design: [-0.02, -0.048, 0.006]
- hold-out: [-0.013, -0.038, 0.018]
- hold-out top-tercile minus bottom-tercile avg R (point, CI): [0.029, -0.099, 0.162]

**Per-component bins** (live points → realised avg R). A sound score would have R rising with points in both periods.

| Component | Bin | Live pts | Design n | Design avg R | Hold-out n | Hold-out avg R |
|---|---|---|---|---|---|---|
| rsi | 0-38 | 0 | 10 | -0.381 | 12 | -0.277 |
| rsi | 38-45 | 8 | 700 | -0.062 | 487 | -0.101 |
| rsi | 45-62 | 20 | 7097 | -0.022 | 4167 | +0.027 |
| rsi | 62-70 | 13 | 702 | -0.056 | 426 | +0.315 |
| rsi | 70-76 | 4 | 110 | +0.157 | 56 | +0.388 |
| volr | 0-0.7 | 3 | 1826 | -0.045 | 1109 | +0.005 |
| volr | 0.7-1.2 | 7 | 3474 | -0.037 | 2050 | +0.065 |
| volr | 1.2-1.8 | 13 | 1822 | +0.010 | 1135 | -0.034 |
| volr | 1.8+ | 20 | 1497 | -0.023 | 854 | +0.136 |
| nrising | 1 | 3 | 8619 | -0.026 | 5148 | +0.042 |
| near52 | 0 | 0 | 875 | -0.009 | 557 | +0.174 |
| near52 | 1 | 3 | 7744 | -0.028 | 4591 | +0.026 |
| setup | PULLBACK_EMA20 | 20 | 3966 | -0.062 | 2435 | +0.006 |
| setup | PULLBACK_EMA50 | 14 | 2873 | -0.019 | 1685 | -0.044 |
| setup | COMPRESSION | 12 | 58 | -0.076 | 95 | +0.324 |
| setup | BREAKOUT_CONT | 10 | 414 | -0.056 | 189 | +0.313 |
| setup | TRENDING | 6 | 1308 | +0.078 | 744 | +0.250 |

Rank agreement between live points and realised R (design, hold-out); +1 = score is right, -1 = backwards:
- rsi: (0.4, 0.3)
- volr: (0.8, 0.4)
- setup: (-0.5, -0.5)

**Learned additive score** (bin means from the design period only, shrunk toward 0), evaluated on the hold-out:
- Spearman: [-0.065, -0.102, -0.029]
- top minus bottom tercile avg R: [0.049, -0.097, 0.2]

Compare with the live score above. If the learned score's CI also spans 0, no component of the score carries a dependable signal and the ranking should be dropped rather than refitted.

## Score diagnosis: slow exit: next-open, chandelier(3 ATR), 120d

Design n=4314, hold-out n=2569.

**Does the live score predict R?** Spearman (point, month-clustered 95% CI):
- design: [0.005, -0.03, 0.04]
- hold-out: [-0.003, -0.04, 0.037]
- hold-out top-tercile minus bottom-tercile avg R (point, CI): [0.022, -0.202, 0.252]

**Per-component bins** (live points → realised avg R). A sound score would have R rising with points in both periods.

| Component | Bin | Live pts | Design n | Design avg R | Hold-out n | Hold-out avg R |
|---|---|---|---|---|---|---|
| rsi | 0-38 | 0 | 9 | -0.634 | 9 | -0.712 |
| rsi | 38-45 | 8 | 440 | +0.058 | 278 | +0.216 |
| rsi | 45-62 | 20 | 3196 | +0.078 | 1904 | +0.185 |
| rsi | 62-70 | 13 | 578 | +0.010 | 333 | +0.468 |
| rsi | 70-76 | 4 | 91 | -0.319 | 45 | +0.599 |
| volr | 0-0.7 | 3 | 764 | +0.030 | 489 | +0.206 |
| volr | 0.7-1.2 | 7 | 1715 | +0.080 | 1010 | +0.227 |
| volr | 1.2-1.8 | 13 | 1008 | +0.028 | 606 | +0.212 |
| volr | 1.8+ | 20 | 827 | +0.068 | 464 | +0.280 |
| nrising | 1 | 3 | 4314 | +0.057 | 2569 | +0.229 |
| near52 | 0 | 0 | 434 | +0.180 | 225 | +0.091 |
| near52 | 1 | 3 | 3880 | +0.043 | 2344 | +0.242 |
| setup | PULLBACK_EMA20 | 20 | 2088 | +0.046 | 1351 | +0.201 |
| setup | PULLBACK_EMA50 | 14 | 1119 | +0.073 | 619 | +0.146 |
| setup | COMPRESSION | 12 | 34 | +0.041 | 65 | +0.145 |
| setup | BREAKOUT_CONT | 10 | 287 | -0.000 | 138 | +0.481 |
| setup | TRENDING | 6 | 786 | +0.083 | 396 | +0.382 |

Rank agreement between live points and realised R (design, hold-out); +1 = score is right, -1 = backwards:
- rsi: (0.9, 0.1)
- volr: (0.0, 0.8)
- setup: (-0.1, -0.5)

**Learned additive score** (bin means from the design period only, shrunk toward 0), evaluated on the hold-out:
- Spearman: [-0.017, -0.052, 0.017]
- top minus bottom tercile avg R: [-0.13, -0.345, 0.081]

Compare with the live score above. If the learned score's CI also spans 0, no component of the score carries a dependable signal and the ranking should be dropped rather than refitted.
