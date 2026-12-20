# Pre-registered experiments (PREREG_v1)

Universe U159_v2 (159 symbols with data, survivorship bias present), data cutoff 2026-12-18, commit 903fd1ed80, pre-registration `b54dc824b8ed`. Realistic execution model; Bonferroni family of 8.

**C0 retained: yes.** Candidates adopted for forward testing: none.

| ID | Change | Design net (CAGR / maxDD / Calmar) | P1 sample | P2 net edge vs C0 (CI of daily diff, %) | P3 yrs better | P4 | Hold-out | Result |
|---|---|---|---|---|---|---|---|---|
| C0 | control | 4.37% / -14.12% / Calmar 0.31 | — | — | — | — | — | control |
| H1 | relative-strength filter | 10.32% / -11.97% / Calmar 0.862 | 1969 tr / 109 mo | [-0.00581, 0.05074] | 6/8 | 10.32 | not opened | failed (P2_net_edge_vs_C0) |
| H2 | near 52-week high | 4.65% / -12.31% / Calmar 0.378 | 2799 tr / 109 mo | [-0.022, 0.02655] | 5/8 | 4.65 | not opened | failed (P2_net_edge_vs_C0) |
| H3 | liquidity floor | 2.12% / -16.44% / Calmar 0.129 | 5075 tr / 109 mo | [-0.02673, 0.00844] | 3/8 | 2.12 | not opened | failed (P2_net_edge_vs_C0, P3_consistency) |
| H4 | volatility cap | 6.06% / -13.76% / Calmar 0.44 | 4520 tr / 108 mo | [-0.01374, 0.02818] | 4/8 | 6.06 | not opened | failed (P2_net_edge_vs_C0, P3_consistency) |
| H5 | higher score bar | 6.89% / -13.62% / Calmar 0.506 | 3580 tr / 109 mo | [-0.00659, 0.02772] | 5/8 | 6.89 | not opened | failed (P2_net_edge_vs_C0) |
| H6 | bull-regime only | 4.19% / -16.77% / Calmar 0.25 | 4705 tr / 98 mo | [-0.02295, 0.02125] | 3/8 | 4.19 | not opened | failed (P2_net_edge_vs_C0, P3_consistency) |
| H7 | smaller positions, more of them | 4.91% / -11.63% / Calmar 0.422 | 5380 tr / 109 mo | [-0.01138, 0.01484] | 5/8 | 4.91 | not opened | failed (P2_net_edge_vs_C0) |
| H8 | shorter maximum hold | 4.24% / -13.33% / Calmar 0.318 | 5922 tr / 109 mo | [-0.02535, 0.02342] | 5/8 | 4.24 | not opened | failed (P2_net_edge_vs_C0) |

## Score predictiveness (design window)

no reliable evidence that the 0-100 score predicts R: it is a qualifier, not a conviction measure. Spearman [-0.037, -0.065, -0.004], tercile gap [0.206, -0.027, 0.433].

## C0 versus same-universe benchmarks (design window; net of costs for C0)

| Series | CAGR % | MaxDD % | Calmar | Sharpe | Sortino |
|---|---|---|---|---|---|
| C0 (net, realistic costs) | 4.37 | -14.12 | 0.31 | 0.608 | 0.846 |
| Equal-weight universe | 23.98 | -38.01 | 0.631 | 1.388 | 1.866 |
| Equal-weight universe, exposure-matched (33.3% invested, cash 0%) | 7.76 | -14.32 | 0.542 | 1.388 | 1.866 |
| Equal-weight universe, volatility-matched to C0 (7.66%) | 10.65 | -19.1 | 0.557 | 1.388 | 1.866 |
| Momentum-30 replica | 31.41 | -37.41 | 0.84 | 1.549 | 2.127 |
| Momentum-30 replica, exposure-matched (33.3% invested, cash 0%) | 9.97 | -14.02 | 0.712 | 1.549 | 2.127 |
| Momentum-30 replica, volatility-matched to C0 (7.66%) | 12.0 | -16.58 | 0.724 | 1.549 | 2.127 |
| Nifty 50 | 11.19 | -38.44 | 0.291 | 0.738 | 1.013 |
| Nifty 50, exposure-matched (33.3% invested, cash 0%) | 3.91 | -14.45 | 0.27 | 0.738 | 1.013 |
| Nifty 50, volatility-matched to C0 (7.66%) | 5.36 | -19.54 | 0.275 | 0.738 | 1.013 |

Hold-out (2025+) figures for C0 and the benchmarks are in the JSON as reference only; C0 was selected using data that includes this period.

Failed variants stay in this report and in reports/experiments/history/. Passing a pre-registered test is a reason for forward paper testing, not for live capital.