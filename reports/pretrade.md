# Pre-trade checklist: **NO-GO** (paper only)

Generated 2026-12-23T21:31:03+00:00.

| Check | Result | Detail |
|---|---|---|
| P1 block | ✅ | scan data cutoff 2026-12-23 vs expected session 2026-12-23 (0 behind) |
| P2 block | ✅ | scan provenance current |
| P3 block | ❌ | data quality UNTRUSTED: the Nifty 50 has no official bar for 2026-12-23 (last: 2026-12-21) |
| P4 block | ❌ | health FAIL: new entries NOT allowed |
| P5 block | ✅ | event log verified (1373 events) |
| P6 block | ❌ | ledger reconciliation 16 issue(s): needs_data |
| P7 block | ✅ | live execution disabled (paper only) |
| P8 block | ✅ | control C0 and pre-registration intact |
| P9 warn | ⚠️ | holiday calendar has 0 entries for 2026: add exchange holidays to market_holidays.json |
| P10 warn | ✅ | backtest evidence current |
| P11 info | ✅ | kill switch ENGAGED (no real orders possible; paper tracking continues) |

## No entries allowed today


## Rejected

- *: entries blocked: data quality UNTRUSTED: the Nifty 50 has no official bar for 2026-12-23 (last: 2026-12-21); health FAIL: new entries NOT allowed; ledger reconciliation 16 issue(s): needs_data

A GO means the checks passed, not that the trade is wise. Paper only: no order is sent anywhere.