# C0 baseline reproduction

Control C0 (`c0_hash` 5e7924a41b0ee220) reproduced from raw data. Universe U159_v2 (159 configured, 159 with data), data cutoff 2026-12-04, commit 9feb0f7b92.

Trades: 5051 · trades digest `94cf0e872377edf4` (identical data and code give an identical digest).

| Slice | Trades | Win | Avg R | 95% CI (naive iid) | PF |
|---|---|---|---|---|---|
| All | 5051 | 0.268 | 0.366 | [np.float64(0.27), np.float64(0.463)] | 1.66 |
| Design (before 2023) | 3228 | 0.251 | 0.211 | [np.float64(0.113), np.float64(0.308)] | 1.37 |
| Hold-out (2023+) | 1823 | 0.3 | 0.641 | [np.float64(0.437), np.float64(0.845)] | 2.16 |

Portfolio, full period: `{"accepted": 289, "rejected_by_limits": 4762, "final_equity": 1017376.0, "total_return_pct": 80.1, "cagr_pct": 6.8, "max_drawdown_pct": -14.1, "longest_drawdown_days": 621, "years": 8.99, "liquidity_limited_orders": 0, "avg_exposure_pct": 34.9, "max_exposure_pct": 56.2, "time_in_cash_pct": 0.8, "avg_positions": 2.79}`

Portfolio, hold-out from a fresh start: `{"accepted": 141, "rejected_by_limits": 1682, "final_equity": 765213.0, "total_return_pct": 35.4, "cagr_pct": 8.0, "max_drawdown_pct": -15.7, "longest_drawdown_days": 621, "years": 3.92, "liquidity_limited_orders": 0, "avg_exposure_pct": 36.7, "max_exposure_pct": 56.6, "time_in_cash_pct": 0.1, "avg_positions": 2.78}`

**Reproduces the frozen baseline within tolerance.**