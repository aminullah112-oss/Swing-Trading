# Backtest: trigger

Config: `{"min_score": 72, "trigger": "prior_high", "target_r": 0.0, "exit_mode": "ema20", "trail_k": 3.0, "max_hold": 40, "slippage_bps": 10.0, "cost_bps": 15.0, "capital": 565000, "risk_pct": 0.005, "max_pos_pct": 0.25, "max_open_risk": 0.015, "split_date": "2023-01-01", "cost_buy_bps": null, "cost_sell_bps": null, "participation_cap": null, "adv_cap": null}`

| Slice | Trades | Win | Avg R (naive iid 95% CI, too narrow: trades cluster by date) | PF | Worst R |
|---|---|---|---|---|---|
| ALL | 10195 | 27% | +0.04 (+0.01..+0.07) | 1.09 | -3.46 |
| Design period | 6394 | 26% | -0.00 (-0.04..+0.03) | 0.99 | -3.43 |
| Hold-out (from 2023-01-01) | 3801 | 29% | +0.10 (+0.04..+0.17) | 1.26 | -3.46 |
| Score: 72-79 | 2762 | 29% | +0.04 (-0.02..+0.10) | 1.11 | -2.95 |
| Score: 80-89 | 5011 | 26% | +0.05 (+0.01..+0.10) | 1.14 | -3.46 |
| Score: 90+ | 2422 | 27% | -0.01 (-0.06..+0.06) | 0.99 | -3.43 |
| Setup: BREAKOUT_CONT | 331 | 37% | +0.22 (-0.10..+0.55) | 1.33 | -1.89 |
| Setup: COMPRESSION | 111 | 32% | +0.02 (-0.32..+0.37) | 1.04 | -1.88 |
| Setup: PULLBACK_EMA20 | 5136 | 25% | +0.01 (-0.03..+0.04) | 1.02 | -3.46 |
| Setup: PULLBACK_EMA50 | 3122 | 28% | +0.02 (-0.03..+0.07) | 1.06 | -2.43 |
| Setup: TRENDING | 1495 | 32% | +0.14 (+0.03..+0.24) | 1.25 | -2.95 |
| Regime: bear | 1214 | 29% | +0.02 (-0.07..+0.10) | 1.04 | -3.46 |
| Regime: bull | 8981 | 27% | +0.04 (+0.01..+0.07) | 1.1 | -3.43 |
| Exit: ema20 | 9119 | 27% | -0.06 (-0.07..-0.03) | 0.84 | -3.26 |
| Exit: ema20_pending | 1 | 0% | -0.42 (n/a: 1 trade) | 0.0 | -0.42 |
| Exit: end_of_data | 26 | 77% | +1.93 (+0.95..+2.90) | 18.24 | -0.99 |
| Exit: gap_stop | 29 | 0% | -1.78 (-2.00..-1.57) | 0.0 | -3.46 |
| Exit: stop | 723 | 0% | -1.35 (-1.36..-1.34) | 0.0 | -2.62 |
| Exit: time | 297 | 100% | +6.26 (+5.83..+6.68) | None | 1.12 |
| Year: 2017 | 183 | 36% | +0.21 (+0.02..+0.40) | 1.64 | -1.52 |
| Year: 2018 | 968 | 22% | -0.18 (-0.25..-0.12) | 0.58 | -2.05 |
| Year: 2019 | 1097 | 23% | -0.12 (-0.18..-0.05) | 0.72 | -2.32 |
| Year: 2020 | 1046 | 31% | +0.23 (+0.12..+0.35) | 1.62 | -3.43 |
| Year: 2021 | 1918 | 29% | +0.07 (+0.00..+0.14) | 1.19 | -1.84 |
| Year: 2022 | 1182 | 24% | -0.11 (-0.19..-0.04) | 0.74 | -1.85 |
| Year: 2023 | 1294 | 34% | +0.47 (+0.33..+0.61) | 2.34 | -2.32 |
| Year: 2024 | 1210 | 27% | -0.02 (-0.11..+0.07) | 0.95 | -2.62 |
| Year: 2025 | 674 | 25% | -0.13 (-0.22..-0.03) | 0.7 | -3.01 |
| Year: 2026 | 623 | 25% | -0.15 (-0.26..-0.04) | 0.67 | -3.46 |

Portfolio: `{"accepted": 783, "rejected_by_limits": 9412, "final_equity": 338239.0, "total_return_pct": -40.1, "cagr_pct": -5.5, "max_drawdown_pct": -44.7, "longest_drawdown_days": 2196, "years": 8.99, "liquidity_limited_orders": 0, "avg_exposure_pct": 31.5, "max_exposure_pct": 52.0, "time_in_cash_pct": 1.5, "avg_positions": 2.58}`
Benchmark (Nifty buy&hold): `{"cagr_pct": 11.0, "max_drawdown_pct": -38.4}`

**Limitations:** survivorship bias (today's universe), StockEdge flag not testable, daily bars only (stop assumed first if stop and target share a bar), Yahoo data. Treat as an optimistic upper bound; an edge that fails here is unlikely to exist, one that passes is not yet proven.