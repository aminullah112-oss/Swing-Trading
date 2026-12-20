# Backtest: trigger

Config: `{"min_score": 72, "trigger": "prior_high", "target_r": 0.0, "exit_mode": "ema20", "trail_k": 3.0, "max_hold": 40, "slippage_bps": 10.0, "cost_bps": 15.0, "capital": 565000, "risk_pct": 0.005, "max_pos_pct": 0.25, "max_open_risk": 0.015, "split_date": "2023-01-01", "cost_buy_bps": null, "cost_sell_bps": null, "participation_cap": null, "adv_cap": null}`

| Slice | Trades | Win | Avg R (naive iid 95% CI, too narrow: trades cluster by date) | PF | Worst R |
|---|---|---|---|---|---|
| ALL | 10137 | 27% | +0.04 (+0.01..+0.07) | 1.09 | -3.46 |
| Design period | 6303 | 26% | -0.00 (-0.04..+0.03) | 0.99 | -3.43 |
| Hold-out (from 2023-01-01) | 3834 | 29% | +0.11 (+0.05..+0.17) | 1.26 | -3.46 |
| Score: 72-79 | 2758 | 29% | +0.05 (-0.02..+0.11) | 1.11 | -2.95 |
| Score: 80-89 | 4986 | 26% | +0.05 (+0.01..+0.10) | 1.14 | -3.46 |
| Score: 90+ | 2393 | 27% | -0.01 (-0.07..+0.05) | 0.98 | -3.43 |
| Setup: BREAKOUT_CONT | 340 | 37% | +0.24 (-0.08..+0.56) | 1.36 | -1.89 |
| Setup: COMPRESSION | 111 | 32% | -0.00 (-0.34..+0.34) | 1.0 | -1.88 |
| Setup: PULLBACK_EMA20 | 5075 | 25% | +0.01 (-0.03..+0.04) | 1.02 | -3.46 |
| Setup: PULLBACK_EMA50 | 3103 | 28% | +0.02 (-0.03..+0.07) | 1.05 | -2.43 |
| Setup: TRENDING | 1508 | 32% | +0.14 (+0.04..+0.25) | 1.27 | -2.95 |
| Regime: bear | 1210 | 29% | +0.03 (-0.06..+0.12) | 1.07 | -3.46 |
| Regime: bull | 8927 | 27% | +0.04 (+0.01..+0.07) | 1.1 | -3.43 |
| Exit: ema20 | 9057 | 27% | -0.06 (-0.08..-0.04) | 0.83 | -3.26 |
| Exit: ema20_pending | 3 | 0% | -0.32 (-0.73..+0.10) | 0.0 | -0.74 |
| Exit: end_of_data | 27 | 85% | +2.49 (+1.49..+3.49) | 46.11 | -0.97 |
| Exit: gap_stop | 29 | 0% | -1.78 (-2.00..-1.57) | 0.0 | -3.46 |
| Exit: stop | 722 | 0% | -1.35 (-1.36..-1.34) | 0.0 | -2.62 |
| Exit: time | 299 | 100% | +6.26 (+5.84..+6.68) | None | 1.12 |
| Year: 2017 | 90 | 41% | +0.30 (+0.03..+0.56) | 2.11 | -1.14 |
| Year: 2018 | 974 | 22% | -0.18 (-0.25..-0.12) | 0.58 | -2.05 |
| Year: 2019 | 1096 | 23% | -0.11 (-0.18..-0.04) | 0.72 | -2.32 |
| Year: 2020 | 1042 | 31% | +0.24 (+0.12..+0.35) | 1.64 | -3.43 |
| Year: 2021 | 1921 | 29% | +0.07 (+0.00..+0.14) | 1.19 | -1.84 |
| Year: 2022 | 1180 | 24% | -0.11 (-0.19..-0.04) | 0.75 | -1.85 |
| Year: 2023 | 1296 | 34% | +0.47 (+0.33..+0.60) | 2.33 | -2.32 |
| Year: 2024 | 1209 | 27% | -0.02 (-0.11..+0.07) | 0.95 | -2.62 |
| Year: 2025 | 674 | 25% | -0.13 (-0.22..-0.03) | 0.7 | -3.01 |
| Year: 2026 | 655 | 26% | -0.13 (-0.24..-0.02) | 0.72 | -3.46 |

Portfolio: `{"accepted": 776, "rejected_by_limits": 9361, "final_equity": 364318.0, "total_return_pct": -35.5, "cagr_pct": -4.8, "max_drawdown_pct": -42.1, "longest_drawdown_days": 2196, "years": 8.99, "liquidity_limited_orders": 0, "avg_exposure_pct": 31.7, "max_exposure_pct": 52.7, "time_in_cash_pct": 1.3, "avg_positions": 2.58}`
Benchmark (Nifty buy&hold): `{"cagr_pct": 10.5, "max_drawdown_pct": -38.4}`

**Limitations:** survivorship bias (today's universe), StockEdge flag not testable, daily bars only (stop assumed first if stop and target share a bar), Yahoo data. Treat as an optimistic upper bound; an edge that fails here is unlikely to exist, one that passes is not yet proven.