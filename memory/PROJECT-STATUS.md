# Project Status

## Current state
- Mode: **PAPER** (Alpaca paper account)
- Phase: live paper — first rebalance executed 2026-10-01 (inception); next signal 2026-10-30
- Circuit breaker: not tripped (source of truth: `memory/state.json`)

## Latest health
- Date: 2026-12-18
- Equity: $95,692.65 (day change: -0.29%)
- Drawdown: -5.34% | High-water mark: $101,092.20
- Circuit breaker: not tripped (thresholds: -20% drawdown, -5% daily)
- Positions (targets from signal 2026-11):

| Symbol | Weight % | Target % | Drift % |
|---|---|---|---|
| SGOV | 99.55 | 100.0 | -0.45 |

- Cash: $426.27
- Alerts: none
- Note: portfolio is 100% SGOV (Core trend filter OFF, Shield all cash). Today's -0.29% looks like SGOV's second December ex-dividend date (listed 2026-12-18, paid 12-23; third-party source, not confirmed with iShares). It is not a price loss and needs no action. Signal: noop (not month-end; next 2026-12-31). Review: noop (not first trading day).
- Timestamp: 2026-12-18 ~21:35 UTC

## Milestones
- [x] 2026-09-23 Repo scaffolded, engine + tests written
- [x] 2026-09-23 API keys added to cloud environment
- [x] 2026-09-23 Routines created and first manual runs verified
- [x] 2026-09-30 First live-paper month-end signal
- [x] 2026-10-01 First paper rebalance executed
- [ ] Historical backtest to settle paper ambiguities
