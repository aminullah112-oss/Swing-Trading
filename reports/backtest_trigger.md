# Backtest: trigger

Config: `{"min_score": 72, "trigger": "prior_high", "target_r": 0.0, "exit_mode": "ema20", "trail_k": 3.0, "max_hold": 40, "slippage_bps": 10.0, "cost_bps": 15.0, "capital": 565000, "risk_pct": 0.005, "max_pos_pct": 0.25, "max_open_risk": 0.015, "split_date": "2023-01-01", "cost_buy_bps": null, "cost_sell_bps": null, "participation_cap": null, "adv_cap": null}`

| Slice | Trades | Win | Avg R (naive iid 95% CI, too narrow: trades cluster by date) | PF | Worst R |
|---|---|---|---|---|---|
| ALL | 10144 | 27% | +0.03 (+0.00..+0.06) | 1.08 | -3.46 |
| Design period | 6296 | 26% | -0.01 (-0.05..+0.02) | 0.97 | -3.43 |
| Hold-out (from 2023-01-01) | 3848 | 28% | +0.10 (+0.04..+0.16) | 1.25 | -3.46 |
| Score: 72-79 | 2748 | 29% | +0.04 (-0.02..+0.10) | 1.1 | -2.95 |
| Score: 80-89 | 4982 | 26% | +0.05 (+0.01..+0.10) | 1.13 | -3.46 |
| Score: 90+ | 2414 | 26% | -0.02 (-0.08..+0.04) | 0.95 | -3.43 |
| Setup: BREAKOUT_CONT | 337 | 36% | +0.20 (-0.12..+0.52) | 1.3 | -1.89 |
| Setup: COMPRESSION | 111 | 31% | +0.01 (-0.33..+0.36) | 1.02 | -1.88 |
| Setup: PULLBACK_EMA20 | 5120 | 25% | -0.00 (-0.04..+0.04) | 1.0 | -3.46 |
| Setup: PULLBACK_EMA50 | 3080 | 27% | +0.02 (-0.03..+0.07) | 1.05 | -2.43 |
| Setup: TRENDING | 1496 | 32% | +0.14 (+0.03..+0.24) | 1.25 | -2.95 |
| Regime: bear | 1212 | 28% | +0.02 (-0.06..+0.11) | 1.06 | -3.46 |
| Regime: bull | 8932 | 27% | +0.03 (-0.00..+0.07) | 1.08 | -3.43 |
| Exit: ema20 | 9066 | 27% | -0.06 (-0.08..-0.04) | 0.82 | -3.26 |
| Exit: ema20_pending | 6 | 33% | -0.09 (-0.41..+0.23) | 0.56 | -0.42 |
| Exit: end_of_data | 15 | 80% | +1.98 (+0.81..+3.15) | 122.17 | -0.11 |
| Exit: gap_stop | 29 | 0% | -1.78 (-2.00..-1.57) | 0.0 | -3.46 |
| Exit: stop | 727 | 0% | -1.35 (-1.37..-1.34) | 0.0 | -2.62 |
| Exit: time | 301 | 100% | +6.26 (+5.84..+6.67) | None | 1.12 |
| Year: 2017 | 47 | 43% | +0.24 (-0.11..+0.60) | 1.83 | -2.34 |
| Year: 2018 | 998 | 22% | -0.20 (-0.26..-0.13) | 0.56 | -2.05 |
| Year: 2019 | 1099 | 23% | -0.12 (-0.19..-0.05) | 0.72 | -2.32 |
| Year: 2020 | 1048 | 31% | +0.24 (+0.12..+0.35) | 1.63 | -3.43 |
| Year: 2021 | 1920 | 28% | +0.07 (+0.00..+0.13) | 1.19 | -1.84 |
| Year: 2022 | 1184 | 24% | -0.11 (-0.19..-0.04) | 0.74 | -1.85 |
| Year: 2023 | 1297 | 34% | +0.47 (+0.33..+0.60) | 2.33 | -2.32 |
| Year: 2024 | 1209 | 27% | -0.02 (-0.11..+0.07) | 0.95 | -2.62 |
| Year: 2025 | 674 | 25% | -0.13 (-0.22..-0.03) | 0.7 | -3.01 |
| Year: 2026 | 668 | 25% | -0.15 (-0.26..-0.05) | 0.67 | -3.46 |

Portfolio: `{"accepted": 791, "rejected_by_limits": 9353, "final_equity": 346468.0, "total_return_pct": -38.7, "cagr_pct": -5.3, "max_drawdown_pct": -43.2, "longest_drawdown_days": 2213, "years": 8.99, "liquidity_limited_orders": 0, "avg_exposure_pct": 31.3, "max_exposure_pct": 52.4, "time_in_cash_pct": 1.2, "avg_positions": 2.58}`
Benchmark (Nifty buy&hold): `{"cagr_pct": 10.3, "max_drawdown_pct": -38.4}`

**Limitations:** survivorship bias (today's universe), StockEdge flag not testable, daily bars only (stop assumed first if stop and target share a bar), Yahoo data. Treat as an optimistic upper bound; an edge that fails here is unlikely to exist, one that passes is not yet proven.