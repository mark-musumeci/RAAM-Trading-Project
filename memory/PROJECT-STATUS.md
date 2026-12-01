# Project Status

## Current state
- Mode: **PAPER** (Alpaca paper account)
- Phase: live paper — first rebalance executed 2026-10-01 (inception); next signal 2026-10-30
- Circuit breaker: not tripped (source of truth: `memory/state.json`)

## Latest health
- Date: 2026-12-01 (first trading day of December)
- Equity: $95,805.92 (day change: +0.65%)
- Drawdown: -5.23% | High-water mark: $101,092.20
- Circuit breaker: not tripped (thresholds: -20% drawdown, -5% daily)
- Positions (targets from signal 2026-11, rebalanced this morning):

| Symbol | Weight % | Target % | Drift % |
|---|---|---|---|
| SGOV | 99.55 | 100.0 | -0.45 |

- Cash: $427.73
- Alerts: none
- Note: the portfolio is 100% SGOV (Core trend filter OFF, Shield all cash) after this morning's 5/5-filled rebalance. Signal: noop (not month-end). The November review was written: C&S -5.45% vs 60/40 -1.74%. Checkpoint 1 scorecard: 7 pass / 1 fail (O2, the 11-02 first-attempt halt, already fixed).
- Timestamp: 2026-12-01 ~21:45 UTC

## Milestones
- [x] 2026-09-23 Repo scaffolded, engine + tests written
- [x] 2026-09-23 API keys added to cloud environment
- [x] 2026-09-23 Routines created and first manual runs verified
- [x] 2026-09-30 First live-paper month-end signal
- [x] 2026-10-01 First paper rebalance executed
- [ ] Historical backtest to settle paper ambiguities
