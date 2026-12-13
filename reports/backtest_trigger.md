# Backtest: trigger

Config: `{"min_score": 72, "trigger": "prior_high", "target_r": 0.0, "exit_mode": "ema20", "trail_k": 3.0, "max_hold": 40, "slippage_bps": 10.0, "cost_bps": 15.0, "capital": 565000, "risk_pct": 0.005, "max_pos_pct": 0.25, "max_open_risk": 0.015, "split_date": "2023-01-01", "cost_buy_bps": null, "cost_sell_bps": null, "participation_cap": null, "adv_cap": null}`

| Slice | Trades | Win | Avg R (naive iid 95% CI, too narrow: trades cluster by date) | PF | Worst R |
|---|---|---|---|---|---|
| ALL | 10158 | 27% | +0.04 (+0.01..+0.07) | 1.1 | -3.46 |
| Design period | 6338 | 26% | -0.00 (-0.04..+0.03) | 0.99 | -3.43 |
| Hold-out (from 2023-01-01) | 3820 | 29% | +0.11 (+0.05..+0.17) | 1.26 | -3.46 |
| Score: 72-79 | 2753 | 29% | +0.05 (-0.01..+0.11) | 1.12 | -2.95 |
| Score: 80-89 | 4991 | 27% | +0.05 (+0.01..+0.10) | 1.13 | -3.46 |
| Score: 90+ | 2414 | 27% | +0.00 (-0.06..+0.06) | 1.0 | -3.43 |
| Setup: BREAKOUT_CONT | 335 | 37% | +0.22 (-0.10..+0.54) | 1.33 | -1.89 |
| Setup: COMPRESSION | 110 | 31% | -0.01 (-0.36..+0.34) | 0.98 | -1.88 |
| Setup: PULLBACK_EMA20 | 5104 | 25% | +0.00 (-0.04..+0.04) | 1.01 | -3.46 |
| Setup: PULLBACK_EMA50 | 3114 | 28% | +0.02 (-0.03..+0.07) | 1.07 | -2.43 |
| Setup: TRENDING | 1495 | 33% | +0.15 (+0.04..+0.26) | 1.28 | -2.95 |
| Regime: bear | 1212 | 29% | +0.03 (-0.06..+0.12) | 1.07 | -3.46 |
| Regime: bull | 8946 | 27% | +0.04 (+0.01..+0.07) | 1.1 | -3.43 |
| Exit: ema20 | 9074 | 27% | -0.06 (-0.08..-0.03) | 0.84 | -3.26 |
| Exit: ema20_pending | 2 | 50% | +0.42 (-1.78..+2.62) | 2.2 | -0.7 |
| Exit: end_of_data | 30 | 80% | +2.01 (+1.07..+2.94) | 39.55 | -0.61 |
| Exit: gap_stop | 29 | 0% | -1.78 (-2.00..-1.57) | 0.0 | -3.46 |
| Exit: stop | 725 | 0% | -1.35 (-1.36..-1.34) | 0.0 | -2.62 |
| Exit: time | 298 | 100% | +6.25 (+5.83..+6.67) | None | 1.12 |
| Year: 2017 | 133 | 44% | +0.30 (+0.06..+0.54) | 1.92 | -1.58 |
| Year: 2018 | 963 | 22% | -0.18 (-0.25..-0.11) | 0.59 | -2.05 |
| Year: 2019 | 1097 | 23% | -0.12 (-0.18..-0.05) | 0.72 | -2.32 |
| Year: 2020 | 1047 | 31% | +0.23 (+0.12..+0.35) | 1.62 | -3.43 |
| Year: 2021 | 1916 | 29% | +0.07 (+0.00..+0.14) | 1.19 | -1.84 |
| Year: 2022 | 1182 | 24% | -0.11 (-0.19..-0.04) | 0.75 | -1.85 |
| Year: 2023 | 1295 | 34% | +0.47 (+0.33..+0.61) | 2.34 | -2.32 |
| Year: 2024 | 1211 | 27% | -0.02 (-0.11..+0.06) | 0.95 | -2.62 |
| Year: 2025 | 674 | 25% | -0.13 (-0.22..-0.03) | 0.7 | -3.01 |
| Year: 2026 | 640 | 26% | -0.14 (-0.25..-0.03) | 0.7 | -3.46 |

Portfolio: `{"accepted": 791, "rejected_by_limits": 9367, "final_equity": 334655.0, "total_return_pct": -40.8, "cagr_pct": -5.7, "max_drawdown_pct": -46.4, "longest_drawdown_days": 2192, "years": 8.99, "liquidity_limited_orders": 0, "avg_exposure_pct": 31.5, "max_exposure_pct": 52.3, "time_in_cash_pct": 1.3, "avg_positions": 2.58}`
Benchmark (Nifty buy&hold): `{"cagr_pct": 10.9, "max_drawdown_pct": -38.4}`

**Limitations:** survivorship bias (today's universe), StockEdge flag not testable, daily bars only (stop assumed first if stop and target share a bar), Yahoo data. Treat as an optimistic upper bound; an edge that fails here is unlikely to exist, one that passes is not yet proven.