# Readiness scorecard: 1.0/10 — PAPER ONLY

Generated 2026-12-23T19:57:47+00:00. Live risk allowed: **0.0%** per trade.

| Gate | Points | Status | Value / detail |
|---|---|---|---|
| B1 Live variant passes the pre-registered backtest gates | 0.5/0.5 | ✅ pass | G1/G2/G3 = True/True/True — variant prior_high/ema50/h120 |
| U1 Beats buy-and-hold of the same universe AND a momentum-30 replica per unit of drawdown (hold-out) **(critical)** | 0/1 | ❌ fail | strategy 0.56 vs universe buy-and-hold 0.89, momentum-30 replica 1.10 — hold-out CAGR 8.2% / DD -14.8% (reports/benchmarks.md) |
| B2 Survivorship-free backtest passes the same gates (attested) **(critical)** | 0/1.5 | 🖐 not attested | survivorship bias remains: no point-in-time membership file (EDGE_PIT_UNIVERSE); results are survivorship-biased (attestations.json: survivorship_free_backtest_passed also required) |
| F1 At least 100 closed forward signals | 0/1 | ❌ fail | 25 — 4 legacy closed signal(s) excluded |
| F2 At least 182 days of forward record | 0/1 | ❌ fail | 70 |
| F3 Forward expectancy (closed + open) has a 95% CI lower bound above 0 **(critical)** | 0/1.5 | ⏳ not enough data | needs 100+ closed signals and 182+ days first (have 25, 70) |
| F4 Forward expectancy is not clearly below the backtest design-period figure **(critical)** | 0/1 | ⏳ not enough data | needs 100+ closed signals and 182+ days first (have 25, 70) |
| E1 At least 30 live fills with slippage within 2x the model **(critical)** | 0/1 | ⏳ not enough data | {'n_entries': 0, 'n_exits': 0, 'entry_slip_bps': None, 'exit_slip_bps': None} |
| S1 Forward record includes a >=10% Nifty drawdown, rules followed (attested) | 0/0.5 | 🖐 not attested | attestations.json: market_stress_observed |
| O1 Operations healthy: no health FAIL and no data lag | 0/0.5 | ❌ fail | FAIL — latest scan data UNTRUSTED (no actionable signals): the Nifty 50 has no official bar for 2026-12-23 (last: 2026-12-21) |
| R1 Risk limits within safe bounds (risk/trade <= 1%, open risk <= 3%, position <= 25%) | 0.5/0.5 | ✅ pass | {'capital': 565000.0, 'risk_pct': 0.5, 'max_pos_pct': 25.0, 'max_open_risk_pct': 1.5, 'max_per_sector': 2} |

Why not higher: health FAIL (data/ledger untrusted, kill switch or broken pipeline)

Points come only from verified evidence. Gates marked "not attested" need a human to set the flag in `attestations.json` once it is true.