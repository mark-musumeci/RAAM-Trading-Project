# Project Status

## Current state
- Mode: **PAPER** (Alpaca paper account)
- Phase: live paper — first rebalance executed 2026-10-01 (inception); next signal 2026-10-30
- Circuit breaker: not tripped (source of truth: `memory/state.json`)

## Latest health
- Date: 2026-12-31
- Equity: $95,863.64 (day change: +0.07%)
- Drawdown: -5.17% | High-water mark: $101,092.20
- Circuit breaker: not tripped (thresholds: -20% drawdown, -5% daily)
- Positions (targets from signal 2026-11):

| Symbol | Weight % | Target % | Drift % |
|---|---|---|---|
| SGOV | 99.56 | 100.0 | -0.44 |

- Cash: $426.27
- Alerts: none
- Note: signal 2026-12 generated for January 2027: 100% SGOV again (Core trend filter OFF, Shield all cash). Preflight ready; next rebalance day 2027-01-04. Review: noop (not first trading day).
- Timestamp: 2026-12-31 21:34 UTC

## Milestones
- [x] 2026-09-23 Repo scaffolded, engine + tests written
- [x] 2026-09-23 API keys added to cloud environment
- [x] 2026-09-23 Routines created and first manual runs verified
- [x] 2026-09-30 First live-paper month-end signal
- [x] 2026-10-01 First paper rebalance executed
- [ ] Historical backtest to settle paper ambiguities
