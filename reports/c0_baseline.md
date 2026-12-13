# C0 baseline reproduction

Control C0 (`c0_hash` 5e7924a41b0ee220) reproduced from raw data. Universe U159_v2 (159 configured, 159 with data), data cutoff 2026-12-11, commit 203fa51af1.

Trades: 5045 · trades digest `0b140fbe49108711` (identical data and code give an identical digest).

| Slice | Trades | Win | Avg R | 95% CI (naive iid) | PF |
|---|---|---|---|---|---|
| All | 5045 | 0.268 | 0.367 | [np.float64(0.271), np.float64(0.464)] | 1.66 |
| Design (before 2023) | 3209 | 0.249 | 0.21 | [np.float64(0.112), np.float64(0.308)] | 1.37 |
| Hold-out (2023+) | 1836 | 0.302 | 0.642 | [np.float64(0.44), np.float64(0.845)] | 2.17 |

Portfolio, full period: `{"accepted": 297, "rejected_by_limits": 4748, "final_equity": 971939.0, "total_return_pct": 72.0, "cagr_pct": 6.2, "max_drawdown_pct": -14.9, "longest_drawdown_days": 626, "years": 8.99, "liquidity_limited_orders": 0, "avg_exposure_pct": 34.1, "max_exposure_pct": 61.9, "time_in_cash_pct": 0.9, "avg_positions": 2.79}`

Portfolio, hold-out from a fresh start: `{"accepted": 142, "rejected_by_limits": 1694, "final_equity": 774851.0, "total_return_pct": 37.1, "cagr_pct": 8.3, "max_drawdown_pct": -14.8, "longest_drawdown_days": 626, "years": 3.94, "liquidity_limited_orders": 0, "avg_exposure_pct": 36.5, "max_exposure_pct": 56.6, "time_in_cash_pct": 0.3, "avg_positions": 2.78}`

**Drift versus the frozen baseline (investigate before trusting any later comparison):**
- design trades: 3209 vs frozen 3310 (tolerance 3%)