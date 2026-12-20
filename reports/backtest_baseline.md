# Backtest: baseline

Config: `{"min_score": 72, "trigger": "none", "target_r": 0.0, "exit_mode": "ema20", "trail_k": 3.0, "max_hold": 40, "slippage_bps": 10.0, "cost_bps": 15.0, "capital": 565000, "risk_pct": 0.005, "max_pos_pct": 0.25, "max_open_risk": 0.015, "split_date": "2023-01-01", "cost_buy_bps": null, "cost_sell_bps": null, "participation_cap": null, "adv_cap": null}`

| Slice | Trades | Win | Avg R (naive iid 95% CI, too narrow: trades cluster by date) | PF | Worst R |
|---|---|---|---|---|---|
| ALL | 13696 | 29% | -0.00 (-0.03..+0.02) | 1.0 | -3.19 |
| Design period | 8507 | 29% | -0.03 (-0.05..+0.00) | 0.92 | -3.19 |
| Hold-out (from 2023-01-01) | 5189 | 30% | +0.04 (-0.00..+0.09) | 1.11 | -2.94 |
| Score: 72-79 | 3678 | 32% | -0.00 (-0.05..+0.04) | 0.99 | -2.94 |
| Score: 80-89 | 6428 | 28% | -0.00 (-0.04..+0.04) | 1.0 | -2.61 |
| Score: 90+ | 3590 | 28% | +0.00 (-0.05..+0.05) | 1.0 | -3.19 |
| Setup: BREAKOUT_CONT | 608 | 33% | +0.07 (-0.12..+0.27) | 1.12 | -2.61 |
| Setup: COMPRESSION | 154 | 33% | +0.17 (-0.13..+0.47) | 1.32 | -1.8 |
| Setup: PULLBACK_EMA20 | 6330 | 27% | -0.04 (-0.07..-0.01) | 0.89 | -3.19 |
| Setup: PULLBACK_EMA50 | 4541 | 30% | -0.03 (-0.06..+0.01) | 0.91 | -2.43 |
| Setup: TRENDING | 2063 | 32% | +0.14 (+0.05..+0.22) | 1.29 | -2.94 |
| Regime: bear | 1655 | 30% | -0.02 (-0.09..+0.04) | 0.94 | -2.94 |
| Regime: bull | 12041 | 29% | +0.00 (-0.02..+0.03) | 1.01 | -3.19 |
| Exit: ema20 | 11958 | 30% | -0.04 (-0.06..-0.02) | 0.86 | -2.94 |
| Exit: ema20_pending | 5 | 20% | -0.29 (-0.54..-0.05) | 0.11 | -0.52 |
| Exit: end_of_data | 24 | 96% | +3.00 (+1.95..+4.06) | 248.26 | -0.29 |
| Exit: gap_stop | 70 | 0% | -0.97 (-1.15..-0.79) | 0.0 | -3.19 |
| Exit: stop | 1330 | 0% | -1.11 (-1.12..-1.10) | 0.0 | -2.62 |
| Exit: time | 309 | 100% | +6.31 (+5.88..+6.73) | None | 1.21 |
| Year: 2017 | 113 | 38% | +0.24 (+0.02..+0.46) | 1.94 | -1.14 |
| Year: 2018 | 1365 | 25% | -0.19 (-0.24..-0.14) | 0.53 | -1.84 |
| Year: 2019 | 1493 | 26% | -0.11 (-0.17..-0.06) | 0.69 | -2.31 |
| Year: 2020 | 1400 | 33% | +0.17 (+0.09..+0.26) | 1.51 | -3.19 |
| Year: 2021 | 2526 | 30% | +0.04 (-0.02..+0.09) | 1.1 | -1.84 |
| Year: 2022 | 1610 | 28% | -0.10 (-0.16..-0.05) | 0.73 | -1.8 |
| Year: 2023 | 1705 | 33% | +0.33 (+0.22..+0.44) | 2.0 | -2.22 |
| Year: 2024 | 1631 | 29% | -0.06 (-0.12..+0.01) | 0.85 | -2.62 |
| Year: 2025 | 934 | 26% | -0.13 (-0.20..-0.06) | 0.66 | -2.94 |
| Year: 2026 | 919 | 27% | -0.13 (-0.21..-0.05) | 0.67 | -2.0 |

Portfolio: `{"accepted": 956, "rejected_by_limits": 12740, "final_equity": 411422.0, "total_return_pct": -27.2, "cagr_pct": -3.5, "max_drawdown_pct": -29.0, "longest_drawdown_days": 2220, "years": 8.99, "liquidity_limited_orders": 0, "avg_exposure_pct": 30.3, "max_exposure_pct": 51.7, "time_in_cash_pct": 1.4, "avg_positions": 2.52}`
Benchmark (Nifty buy&hold): `{"cagr_pct": 10.5, "max_drawdown_pct": -38.4}`

**Limitations:** survivorship bias (today's universe), StockEdge flag not testable, daily bars only (stop assumed first if stop and target share a bar), Yahoo data. Treat as an optimistic upper bound; an edge that fails here is unlikely to exist, one that passes is not yet proven.