# Project Status

## Current state
- Mode: **PAPER** (Alpaca paper account)
- Phase: live paper — first rebalance executed 2026-10-01 (inception); next signal 2026-10-30
- Circuit breaker: not tripped (source of truth: `memory/state.json`)

## Latest health
- Date: 2026-11-30 (last trading day of November)
- Equity: $95,209.66 (day change: +0.43%)
- Drawdown: -5.82% | High-water mark: $101,092.20
- Circuit breaker: not tripped (thresholds: -20% drawdown, -5% daily)
- Positions:

| Symbol | Weight % | Target % | Drift % |
|---|---|---|---|
| QQQM | 49.60 | 50.0 | -0.40 |
| SGOV | 26.20 | 25.0 | 1.20 |
| VV | 10.09 | 10.0 | 0.09 |
| DBC | 9.40 | 10.0 | -0.60 |
| BTC | 3.98 | 5.0 | -1.02 |

- Alerts: none
- Note: no position fell more than 5%, so no ETF-specific research was run. The drawdown is within the backtest's normal range. The month-end signal (2026-11 → 2026-12) ran: Core trend filter OFF, Shield all below the SGOV hurdle, target **100% SGOV**. Preflight ready for the 2026-12-01 rebalance. Review: noop (not first trading day).
- Timestamp: 2026-11-30 ~21:45 UTC

## Milestones
- [x] 2026-09-23 Repo scaffolded, engine + tests written
- [x] 2026-09-23 API keys added to cloud environment
- [x] 2026-09-23 Routines created and first manual runs verified
- [x] 2026-09-30 First live-paper month-end signal
- [x] 2026-10-01 First paper rebalance executed
- [ ] Historical backtest to settle paper ambiguities
