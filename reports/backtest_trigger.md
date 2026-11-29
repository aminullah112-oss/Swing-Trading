# Backtest: trigger

Config: `{"min_score": 72, "trigger": "prior_high", "target_r": 0.0, "exit_mode": "ema20", "trail_k": 3.0, "max_hold": 40, "slippage_bps": 10.0, "cost_bps": 15.0, "capital": 565000, "risk_pct": 0.005, "max_pos_pct": 0.25, "max_open_risk": 0.015, "split_date": "2023-01-01", "cost_buy_bps": null, "cost_sell_bps": null, "participation_cap": null, "adv_cap": null}`

| Slice | Trades | Win | Avg R (naive iid 95% CI, too narrow: trades cluster by date) | PF | Worst R |
|---|---|---|---|---|---|
| ALL | 10210 | 27% | +0.04 (+0.00..+0.07) | 1.09 | -3.46 |
| Design period | 6420 | 26% | -0.01 (-0.04..+0.03) | 0.99 | -3.43 |
| Hold-out (from 2023-01-01) | 3790 | 29% | +0.10 (+0.04..+0.16) | 1.25 | -3.46 |
| Score: 72-79 | 2773 | 29% | +0.04 (-0.02..+0.10) | 1.1 | -2.95 |
| Score: 80-89 | 5004 | 26% | +0.05 (+0.01..+0.10) | 1.14 | -3.46 |
| Score: 90+ | 2433 | 27% | -0.01 (-0.07..+0.05) | 0.98 | -3.43 |
| Setup: BREAKOUT_CONT | 335 | 36% | +0.20 (-0.12..+0.52) | 1.3 | -1.89 |
| Setup: COMPRESSION | 109 | 31% | -0.01 (-0.35..+0.34) | 0.99 | -1.88 |
| Setup: PULLBACK_EMA20 | 5135 | 25% | +0.01 (-0.03..+0.04) | 1.01 | -3.46 |
| Setup: PULLBACK_EMA50 | 3127 | 28% | +0.02 (-0.03..+0.06) | 1.04 | -2.43 |
| Setup: TRENDING | 1504 | 33% | +0.14 (+0.03..+0.25) | 1.26 | -2.95 |
| Regime: bear | 1214 | 29% | +0.01 (-0.07..+0.10) | 1.03 | -3.46 |
| Regime: bull | 8996 | 27% | +0.04 (+0.00..+0.07) | 1.09 | -3.43 |
| Exit: ema20 | 9130 | 27% | -0.06 (-0.08..-0.04) | 0.83 | -3.26 |
| Exit: ema20_pending | 2 | 0% | -0.22 (-0.22..-0.22) | 0.0 | -0.22 |
| Exit: end_of_data | 27 | 74% | +1.20 (+0.47..+1.94) | 8.02 | -1.38 |
| Exit: gap_stop | 29 | 0% | -1.78 (-2.00..-1.57) | 0.0 | -3.46 |
| Exit: stop | 722 | 0% | -1.35 (-1.37..-1.34) | 0.0 | -2.62 |
| Exit: time | 300 | 100% | +6.24 (+5.83..+6.66) | None | 1.12 |
| Year: 2017 | 213 | 30% | +0.10 (-0.08..+0.28) | 1.26 | -1.74 |
| Year: 2018 | 964 | 22% | -0.18 (-0.25..-0.11) | 0.59 | -2.05 |
| Year: 2019 | 1097 | 23% | -0.12 (-0.18..-0.05) | 0.72 | -2.32 |
| Year: 2020 | 1049 | 31% | +0.23 (+0.12..+0.35) | 1.62 | -3.43 |
| Year: 2021 | 1915 | 29% | +0.07 (+0.00..+0.14) | 1.19 | -1.84 |
| Year: 2022 | 1182 | 24% | -0.11 (-0.19..-0.04) | 0.74 | -1.85 |
| Year: 2023 | 1295 | 34% | +0.47 (+0.33..+0.61) | 2.34 | -2.32 |
| Year: 2024 | 1209 | 27% | -0.02 (-0.11..+0.07) | 0.95 | -2.62 |
| Year: 2025 | 674 | 25% | -0.13 (-0.22..-0.03) | 0.7 | -3.01 |
| Year: 2026 | 612 | 25% | -0.18 (-0.28..-0.07) | 0.62 | -3.46 |

Portfolio: `{"accepted": 791, "rejected_by_limits": 9419, "final_equity": 330772.0, "total_return_pct": -41.5, "cagr_pct": -5.8, "max_drawdown_pct": -46.4, "longest_drawdown_days": 2182, "years": 8.99, "liquidity_limited_orders": 0, "avg_exposure_pct": 31.6, "max_exposure_pct": 52.7, "time_in_cash_pct": 1.3, "avg_positions": 2.57}`
Benchmark (Nifty buy&hold): `{"cagr_pct": 10.6, "max_drawdown_pct": -38.4}`

**Limitations:** survivorship bias (today's universe), StockEdge flag not testable, daily bars only (stop assumed first if stop and target share a bar), Yahoo data. Treat as an optimistic upper bound; an edge that fails here is unlikely to exist, one that passes is not yet proven.