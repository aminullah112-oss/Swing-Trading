# C0 baseline reproduction

Control C0 (`c0_hash` 5e7924a41b0ee220) reproduced from raw data. Universe U159_v2 (159 configured, 159 with data), data cutoff 2026-12-18, commit 903fd1ed80.

Trades: 5037 · trades digest `a820ed324db5ae50` (identical data and code give an identical digest).

| Slice | Trades | Win | Avg R | 95% CI (naive iid) | PF |
|---|---|---|---|---|---|
| All | 5037 | 0.266 | 0.363 | [np.float64(0.266), np.float64(0.46)] | 1.65 |
| Design (before 2023) | 3198 | 0.246 | 0.203 | [np.float64(0.105), np.float64(0.301)] | 1.36 |
| Hold-out (2023+) | 1839 | 0.3 | 0.641 | [np.float64(0.439), np.float64(0.843)] | 2.16 |

Portfolio, full period: `{"accepted": 328, "rejected_by_limits": 4709, "final_equity": 762303.0, "total_return_pct": 34.9, "cagr_pct": 3.4, "max_drawdown_pct": -16.8, "longest_drawdown_days": 1339, "years": 8.99, "liquidity_limited_orders": 0, "avg_exposure_pct": 33.5, "max_exposure_pct": 55.0, "time_in_cash_pct": 0.9, "avg_positions": 2.77}`

Portfolio, hold-out from a fresh start: `{"accepted": 143, "rejected_by_limits": 1696, "final_equity": 774122.0, "total_return_pct": 37.0, "cagr_pct": 8.3, "max_drawdown_pct": -14.8, "longest_drawdown_days": 631, "years": 3.96, "liquidity_limited_orders": 0, "avg_exposure_pct": 36.6, "max_exposure_pct": 56.6, "time_in_cash_pct": 0.3, "avg_positions": 2.78}`

**Drift versus the frozen baseline (investigate before trusting any later comparison):**
- design trades: 3198 vs frozen 3310 (tolerance 3%)