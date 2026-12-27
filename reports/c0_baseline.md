# C0 baseline reproduction

Control C0 (`c0_hash` 5e7924a41b0ee220) reproduced from raw data. Universe U159_v2 (159 configured, 159 with data), data cutoff 2026-12-24, commit 827fe5f308.

Trades: 5058 · trades digest `bb264fc18f320656` (identical data and code give an identical digest).

| Slice | Trades | Win | Avg R | 95% CI (naive iid) | PF |
|---|---|---|---|---|---|
| All | 5058 | 0.263 | 0.35 | [np.float64(0.253), np.float64(0.446)] | 1.62 |
| Design (before 2023) | 3208 | 0.244 | 0.189 | [np.float64(0.091), np.float64(0.287)] | 1.33 |
| Hold-out (2023+) | 1850 | 0.296 | 0.628 | [np.float64(0.427), np.float64(0.829)] | 2.13 |

Portfolio, full period: `{"accepted": 284, "rejected_by_limits": 4774, "final_equity": 951908.0, "total_return_pct": 68.5, "cagr_pct": 6.0, "max_drawdown_pct": -11.5, "longest_drawdown_days": 368, "years": 8.99, "liquidity_limited_orders": 0, "avg_exposure_pct": 34.1, "max_exposure_pct": 55.0, "time_in_cash_pct": 0.6, "avg_positions": 2.8}`

Portfolio, hold-out from a fresh start: `{"accepted": 141, "rejected_by_limits": 1709, "final_equity": 795679.0, "total_return_pct": 40.8, "cagr_pct": 9.0, "max_drawdown_pct": -15.7, "longest_drawdown_days": 635, "years": 3.98, "liquidity_limited_orders": 0, "avg_exposure_pct": 36.8, "max_exposure_pct": 56.6, "time_in_cash_pct": 0.1, "avg_positions": 2.78}`

**Drift versus the frozen baseline (investigate before trusting any later comparison):**
- hold-out portfolio CAGR %: 9.0 vs frozen 6.7 (tolerance 2.0)
- design trades: 3208 vs frozen 3310 (tolerance 3%)