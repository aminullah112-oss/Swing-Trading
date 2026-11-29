# C0 baseline reproduction

Control C0 (`c0_hash` 5e7924a41b0ee220) reproduced from raw data. Universe U159_v2 (159 configured, 159 with data), data cutoff 2026-11-27, commit b8b292b9a2.

Trades: 5058 · trades digest `b7fde6c1aba747a7` (identical data and code give an identical digest).

| Slice | Trades | Win | Avg R | 95% CI (naive iid) | PF |
|---|---|---|---|---|---|
| All | 5058 | 0.268 | 0.36 | [np.float64(0.264), np.float64(0.456)] | 1.64 |
| Design (before 2023) | 3245 | 0.25 | 0.205 | [np.float64(0.108), np.float64(0.302)] | 1.36 |
| Hold-out (2023+) | 1813 | 0.3 | 0.637 | [np.float64(0.433), np.float64(0.841)] | 2.16 |

Portfolio, full period: `{"accepted": 280, "rejected_by_limits": 4778, "final_equity": 1123673.0, "total_return_pct": 98.9, "cagr_pct": 7.9, "max_drawdown_pct": -11.1, "longest_drawdown_days": 343, "years": 8.99, "liquidity_limited_orders": 0, "avg_exposure_pct": 36.0, "max_exposure_pct": 56.3, "time_in_cash_pct": 0.8, "avg_positions": 2.81}`

Portfolio, hold-out from a fresh start: `{"accepted": 141, "rejected_by_limits": 1672, "final_equity": 755904.0, "total_return_pct": 33.8, "cagr_pct": 7.7, "max_drawdown_pct": -15.7, "longest_drawdown_days": 616, "years": 3.9, "liquidity_limited_orders": 0, "avg_exposure_pct": 36.7, "max_exposure_pct": 56.6, "time_in_cash_pct": 0.1, "avg_positions": 2.78}`

**Reproduces the frozen baseline within tolerance.**