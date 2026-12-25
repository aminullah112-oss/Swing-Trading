# Pre-trade checklist: **NO-GO** (paper only)

Generated 2026-12-25T19:40:36+00:00.

| Check | Result | Detail |
|---|---|---|
| P1 block | ❌ | scan data cutoff 2026-12-24 vs expected session 2026-12-25 (1 behind) |
| P2 block | ✅ | scan provenance current |
| P3 block | ❌ | data quality UNTRUSTED: only 0% of symbols have an official daily bar for the expected session 2026-12-25 (need 95%); last-bar dates: {'2026-12-24': 159}; the Nifty 50 has no official bar for 2026-12-25 (last: 2026-12-24) |
| P4 block | ❌ | health FAIL: new entries NOT allowed |
| P5 block | ✅ | event log verified (1454 events) |
| P6 block | ❌ | ledger reconciliation 16 issue(s): needs_data |
| P7 block | ✅ | live execution disabled (paper only) |
| P8 block | ✅ | control C0 and pre-registration intact |
| P9 warn | ⚠️ | holiday calendar has 0 entries for 2026: add exchange holidays to market_holidays.json |
| P10 warn | ✅ | backtest evidence current |
| P11 info | ✅ | kill switch ENGAGED (no real orders possible; paper tracking continues) |

## No entries allowed today


## Rejected

- *: entries blocked: scan data cutoff 2026-12-24 vs expected session 2026-12-25 (1 behind); data quality UNTRUSTED: only 0% of symbols have an official daily bar for the expected session 2026-12-25 (need 95%); last-bar dates: {'2026-12-24': 159}; the Nifty 50 has no official bar for 2026-12-25 (last: 2026-12-24); health FAIL: new entries NOT allowed; ledger reconciliation 16 issue(s): needs_data

A GO means the checks passed, not that the trade is wise. Paper only: no order is sent anywhere.