# Pre-registered experiments (PREREG_v1)

Universe U159_v2 (159 symbols with data, survivorship bias present), data cutoff 2026-12-04, commit 9feb0f7b92, pre-registration `b54dc824b8ed`. Realistic execution model; Bonferroni family of 8.

**C0 retained: yes.** Candidates adopted for forward testing: none.

| ID | Change | Design net (CAGR / maxDD / Calmar) | P1 sample | P2 net edge vs C0 (CI of daily diff, %) | P3 yrs better | P4 | Hold-out | Result |
|---|---|---|---|---|---|---|---|---|
| C0 | control | 5.19% / -14.24% / Calmar 0.364 | — | — | — | — | — | control |
| H1 | relative-strength filter | 11.0% / -12.88% / Calmar 0.855 | 1977 tr / 109 mo | [-0.00363, 0.04684] | 6/8 | 11.0 | not opened | failed (P2_net_edge_vs_C0) |
| H2 | near 52-week high | 5.12% / -12.39% / Calmar 0.414 | 2808 tr / 109 mo | [-0.02154, 0.02338] | 4/8 | 5.12 | not opened | failed (P2_net_edge_vs_C0, P3_consistency) |
| H3 | liquidity floor | 5.28% / -11.97% / Calmar 0.441 | 5084 tr / 109 mo | [-0.01959, 0.02199] | 5/8 | 5.28 | not opened | failed (P2_net_edge_vs_C0) |
| H4 | volatility cap | 7.54% / -14.11% / Calmar 0.534 | 4530 tr / 108 mo | [-0.01385, 0.03342] | 5/8 | 7.54 | not opened | failed (P2_net_edge_vs_C0) |
| H5 | higher score bar | 6.6% / -12.6% / Calmar 0.524 | 3596 tr / 109 mo | [-0.01181, 0.02261] | 4/8 | 6.6 | not opened | failed (P2_net_edge_vs_C0, P3_consistency) |
| H6 | bull-regime only | 4.87% / -18.6% / Calmar 0.262 | 4709 tr / 98 mo | [-0.02736, 0.02232] | 4/8 | 4.87 | not opened | failed (P2_net_edge_vs_C0, P3_consistency) |
| H7 | smaller positions, more of them | 5.77% / -12.19% / Calmar 0.473 | 5391 tr / 109 mo | [-0.01521, 0.01859] | 4/8 | 5.77 | not opened | failed (P2_net_edge_vs_C0, P3_consistency) |
| H8 | shorter maximum hold | 4.59% / -14.46% / Calmar 0.317 | 5931 tr / 109 mo | [-0.02419, 0.01789] | 4/8 | 4.59 | not opened | failed (P2_net_edge_vs_C0, P3_consistency) |

## Score predictiveness (design window)

no reliable evidence that the 0-100 score predicts R: it is a qualifier, not a conviction measure. Spearman [-0.033, -0.06, 0.001], tercile gap [0.181, -0.071, 0.41].

## C0 versus same-universe benchmarks (design window; net of costs for C0)

| Series | CAGR % | MaxDD % | Calmar | Sharpe | Sortino |
|---|---|---|---|---|---|
| C0 (net, realistic costs) | 5.19 | -14.24 | 0.364 | 0.745 | 1.062 |
| Equal-weight universe | 23.25 | -38.01 | 0.612 | 1.35 | 1.814 |
| Equal-weight universe, exposure-matched (33.7% invested, cash 0%) | 7.64 | -14.48 | 0.528 | 1.35 | 1.814 |
| Equal-weight universe, volatility-matched to C0 (7.29%) | 9.83 | -18.23 | 0.539 | 1.35 | 1.814 |
| Momentum-30 replica | 31.41 | -37.41 | 0.84 | 1.549 | 2.127 |
| Momentum-30 replica, exposure-matched (33.7% invested, cash 0%) | 10.1 | -14.17 | 0.712 | 1.549 | 2.127 |
| Momentum-30 replica, volatility-matched to C0 (7.29%) | 11.4 | -15.83 | 0.72 | 1.549 | 2.127 |
| Nifty 50 | 10.61 | -38.44 | 0.276 | 0.705 | 0.968 |
| Nifty 50, exposure-matched (33.7% invested, cash 0%) | 3.77 | -14.62 | 0.258 | 0.705 | 0.968 |
| Nifty 50, volatility-matched to C0 (7.29%) | 4.87 | -18.67 | 0.261 | 0.705 | 0.968 |

Hold-out (2025+) figures for C0 and the benchmarks are in the JSON as reference only; C0 was selected using data that includes this period.

Failed variants stay in this report and in reports/experiments/history/. Passing a pre-registered test is a reason for forward paper testing, not for live capital.