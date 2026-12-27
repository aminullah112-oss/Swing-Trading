# Pre-registered selection experiments (PREREG_v2)

Universe U159_v2 (159 symbols, survivorship bias present), data cutoff 2026-12-24, pre-registration `469617ab5554`. Realistic costs; Bonferroni over 13 tests. **C0 retained: yes.** Candidates: none.

| ID | Change | Design net (CAGR / maxDD / Calmar) | Trades / months | Passed via | Hold-out | Result |
|---|---|---|---|---|---|---|
| C0 | control | 4.06% / -12.27% / Calmar 0.331 | — | — | — | control |
| V2-1 | sector cap | 3.78% / -15.96% / Calmar 0.237 | 5395 / 108 | — | not opened | failed (P2_net_edge_vs_C0) |
| V2-2 | preferred-tier stack | 9.85% / -14.03% / Calmar 0.702 | 816 / 97 | — | not opened | failed (P2_net_edge_vs_C0) |
| V2-3 | volatility-scaled risk | 3.98% / -12.61% / Calmar 0.315 | 5395 / 108 | — | not opened | failed (P2_net_edge_vs_C0, P3_consistency) |

## Already tested, failed, not retested

- admit same-day candidates in momentum-rank order (reports/benchmarks.md (H2)): failed: Calmar 0.21 design / 0.42 hold-out vs baseline 0.67 / 0.42; CI includes zero. Live default: display the rank only; allocation order stays C0's
- halve risk when the Nifty is below its EMA200 (reports/benchmarks.md (H3)): failed: Calmar 0.03 design / 0.29 hold-out; CI includes zero. Live default: off

Every run is kept in reports/experiments/history/. A pass is a reason for forward paper testing only.