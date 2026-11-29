# Score diagnosis

Fixed reference configurations; see research.py docstring for caveats.

## Score diagnosis: baseline: next-open, ema20 exit, 40d

Design n=8680, hold-out n=5134.

**Does the live score predict R?** Spearman (point, month-clustered 95% CI):
- design: [-0.02, -0.047, 0.009]
- hold-out: [-0.014, -0.041, 0.016]
- hold-out top-tercile minus bottom-tercile avg R (point, CI): [0.03, -0.111, 0.172]

**Per-component bins** (live points → realised avg R). A sound score would have R rising with points in both periods.

| Component | Bin | Live pts | Design n | Design avg R | Hold-out n | Hold-out avg R |
|---|---|---|---|---|---|---|
| rsi | 0-38 | 0 | 10 | -0.381 | 12 | -0.277 |
| rsi | 38-45 | 8 | 707 | -0.063 | 487 | -0.101 |
| rsi | 45-62 | 20 | 7145 | -0.025 | 4156 | +0.025 |
| rsi | 62-70 | 13 | 705 | -0.051 | 424 | +0.313 |
| rsi | 70-76 | 4 | 113 | +0.111 | 55 | +0.398 |
| volr | 0-0.7 | 3 | 1837 | -0.051 | 1106 | +0.005 |
| volr | 0.7-1.2 | 7 | 3492 | -0.040 | 2044 | +0.062 |
| volr | 1.2-1.8 | 13 | 1837 | +0.015 | 1133 | -0.037 |
| volr | 1.8+ | 20 | 1514 | -0.027 | 851 | +0.135 |
| nrising | 1 | 3 | 8680 | -0.029 | 5134 | +0.040 |
| near52 | 0 | 0 | 883 | -0.005 | 555 | +0.173 |
| near52 | 1 | 3 | 7797 | -0.031 | 4579 | +0.024 |
| setup | PULLBACK_EMA20 | 20 | 4002 | -0.066 | 2425 | +0.003 |
| setup | PULLBACK_EMA50 | 14 | 2881 | -0.020 | 1684 | -0.046 |
| setup | COMPRESSION | 12 | 57 | -0.086 | 95 | +0.324 |
| setup | BREAKOUT_CONT | 10 | 414 | -0.063 | 188 | +0.298 |
| setup | TRENDING | 6 | 1326 | +0.077 | 742 | +0.252 |

Rank agreement between live points and realised R (design, hold-out); +1 = score is right, -1 = backwards:
- rsi: (0.4, 0.3)
- volr: (0.8, 0.4)
- setup: (-0.5, -0.5)

**Learned additive score** (bin means from the design period only, shrunk toward 0), evaluated on the hold-out:
- Spearman: [-0.063, -0.102, -0.026]
- top minus bottom tercile avg R: [0.068, -0.093, 0.248]

Compare with the live score above. If the learned score's CI also spans 0, no component of the score carries a dependable signal and the ranking should be dropped rather than refitted.

## Score diagnosis: slow exit: next-open, chandelier(3 ATR), 120d

Design n=4357, hold-out n=2557.

**Does the live score predict R?** Spearman (point, month-clustered 95% CI):
- design: [0.007, -0.03, 0.043]
- hold-out: [-0.005, -0.038, 0.038]
- hold-out top-tercile minus bottom-tercile avg R (point, CI): [0.023, -0.195, 0.234]

**Per-component bins** (live points → realised avg R). A sound score would have R rising with points in both periods.

| Component | Bin | Live pts | Design n | Design avg R | Hold-out n | Hold-out avg R |
|---|---|---|---|---|---|---|
| rsi | 0-38 | 0 | 9 | -0.634 | 9 | -0.712 |
| rsi | 38-45 | 8 | 444 | +0.036 | 278 | +0.202 |
| rsi | 45-62 | 20 | 3230 | +0.069 | 1895 | +0.182 |
| rsi | 62-70 | 13 | 580 | +0.008 | 331 | +0.469 |
| rsi | 70-76 | 4 | 94 | -0.342 | 44 | +0.617 |
| volr | 0-0.7 | 3 | 768 | +0.012 | 487 | +0.205 |
| volr | 0.7-1.2 | 7 | 1723 | +0.069 | 1004 | +0.224 |
| volr | 1.2-1.8 | 13 | 1023 | +0.033 | 604 | +0.204 |
| volr | 1.8+ | 20 | 843 | +0.053 | 462 | +0.279 |
| nrising | 1 | 3 | 4357 | +0.047 | 2557 | +0.226 |
| near52 | 0 | 0 | 440 | +0.170 | 223 | +0.084 |
| near52 | 1 | 3 | 3917 | +0.034 | 2334 | +0.239 |
| setup | PULLBACK_EMA20 | 20 | 2116 | +0.045 | 1342 | +0.197 |
| setup | PULLBACK_EMA50 | 14 | 1121 | +0.053 | 619 | +0.137 |
| setup | COMPRESSION | 12 | 33 | +0.037 | 65 | +0.145 |
| setup | BREAKOUT_CONT | 10 | 288 | -0.026 | 137 | +0.486 |
| setup | TRENDING | 6 | 799 | +0.073 | 394 | +0.386 |

Rank agreement between live points and realised R (design, hold-out); +1 = score is right, -1 = backwards:
- rsi: (0.9, 0.1)
- volr: (0.4, 0.4)
- setup: (-0.1, -0.6)

**Learned additive score** (bin means from the design period only, shrunk toward 0), evaluated on the hold-out:
- Spearman: [-0.017, -0.055, 0.021]
- top minus bottom tercile avg R: [-0.147, -0.349, 0.058]

Compare with the live score above. If the learned score's CI also spans 0, no component of the score carries a dependable signal and the ranking should be dropped rather than refitted.
