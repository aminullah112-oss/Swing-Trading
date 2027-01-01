# Pre-trade checklist: **NO-GO** (paper only)

Generated 2027-01-01T21:50:40+00:00.

| Check | Result | Detail |
|---|---|---|
| P1 block | ✅ | scan data cutoff 2027-01-01 vs expected session 2027-01-01 (0 behind) |
| P2 block | ✅ | scan provenance current |
| P3 block | ✅ | data quality TRUSTED |
| P4 block | ❌ | health FAIL: new entries NOT allowed |
| P5 block | ✅ | event log verified (1639 events) |
| P6 block | ❌ | ledger reconciliation 17 issue(s): needs_data |
| P7 block | ✅ | live execution disabled (paper only) |
| P8 block | ✅ | control C0 and pre-registration intact |
| P9 warn | ⚠️ | holiday calendar has 0 entries for 2027: add exchange holidays to market_holidays.json |
| P10 warn | ✅ | backtest evidence current |
| P11 info | ✅ | kill switch ENGAGED (no real orders possible; paper tracking continues) |

## No entries allowed today


## Rejected

- *: entries blocked: health FAIL: new entries NOT allowed; ledger reconciliation 17 issue(s): needs_data

A GO means the checks passed, not that the trade is wise. Paper only: no order is sent anywhere.