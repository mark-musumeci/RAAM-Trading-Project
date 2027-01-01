# Project Status

## Current state
- Mode: **PAPER** (Alpaca paper account)
- Phase: live paper — first rebalance executed 2026-10-01 (inception); next signal 2026-10-30
- Circuit breaker: not tripped (source of truth: `memory/state.json`)

## Latest health
- Date: 2027-01-01 (market holiday, New Year's Day)
- Equity: $95,854.14 (day change: 0.00%)
- Drawdown: -5.18% | High-water mark: $101,092.20
- Circuit breaker: not tripped (thresholds: -20% drawdown, -5% daily)
- Positions (targets from signal 2026-11):

| Symbol | Weight % | Target % | Drift % |
|---|---|---|---|
| SGOV | 99.56 | 100.0 | -0.44 |

- Cash: $426.27
- Alerts: none
- Note: equity is $9.50 below the 2026-12-31 snapshot (a $0.01 difference in the SGOV mark; no trading today). Signal 2026-12 (100% SGOV) is due to execute 2027-01-04, the first trading day. Signal: not month-end. Review: noop, due 2027-01-04.
- Timestamp: 2027-01-01 21:33 UTC

## Milestones
- [x] 2026-09-23 Repo scaffolded, engine + tests written
- [x] 2026-09-23 API keys added to cloud environment
- [x] 2026-09-23 Routines created and first manual runs verified
- [x] 2026-09-30 First live-paper month-end signal
- [x] 2026-10-01 First paper rebalance executed
- [ ] Historical backtest to settle paper ambiguities
