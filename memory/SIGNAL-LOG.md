# Signal Log

One section per month-end signal, written by `scripts/raam.py signal`. Bold = selected.
The machine-readable version (with executed fills) is `memory/signals/YYYY-MM.json`.

## Signal 2026-09 (as of 2026-09-30) -> allocation for 2026-10

| # | ETF | Mom % | Vol % | Avg corr | Trend | rM | rV | rC | Score | Weight |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **RWR** | -0.76 | 10.81 | 0.064 | -2 | 5 | 5 | 2 | 4.001 | 0% |
| 2 | **DBC** | 7.77 | 19.96 | -0.252 | -2 | 2 | 10 | 1 | 4.325 | 20% |
| 3 | **TIP** | -3.77 | 4.65 | 0.385 | -2 | 9 | 1 | 4 | 4.670 | 0% |
| 4 | **IBIT** | 16.92 | 44.23 | 0.231 | -2 | 1 | 12 | 3 | 5.316 | 20% |
| 5 | **AGG** | -3.21 | 5.03 | 0.440 | -2 | 8 | 2 | 7 | 5.670 | 0% |
| 6 | VV | 1.27 | 10.92 | 0.473 | -2 | 3 | 6 | 9 | 5.999 | 0% |
| 7 | IJR | -1.09 | 10.77 | 0.467 | -2 | 6 | 4 | 8 | 6.001 | 0% |
| 8 | EFA | 1.05 | 12.70 | 0.521 | -2 | 4 | 8 | 12 | 7.999 | 0% |
| 9 | IGOV | -4.79 | 7.47 | 0.482 | -2 | 11 | 3 | 10 | 8.005 | 0% |
| 10 | IJH | -2.94 | 11.05 | 0.491 | -2 | 7 | 7 | 11 | 8.336 | 0% |
| 11 | VAW | -5.09 | 16.44 | 0.417 | -2 | 12 | 9 | 5 | 8.671 | 0% |
| 12 | EEM | -4.20 | 22.74 | 0.420 | -2 | 10 | 11 | 6 | 9.004 | 0% |

**Momentum hurdle:** 1.17% (BIL 4-month momentum); selected ETFs at or below it gave their slot to BIL.

**Cap:** IBIT capped at 5% of the portfolio (uncapped 10%); 5% moved to cash.

**Shield (RAAM, 50% of portfolio):** DBC 20%, IBIT 20%, BIL 60%
**Core (fixed):** SPY 30%, AGG 20%

**Core & Shield target allocation:** DBC 10%, AGG 20%, IBIT 5%, BIL 35%, SPY 30%

**Context:** First live-paper signal, so all Shield slots are new entries (no prior holdings). Drivers: DBC ranks best on correlation (-0.25) and 2nd on momentum (+7.8%); IBIT ranks 1st on momentum (+16.9%) but last on volatility (44%), selected on overall score; its 10% Shield-slice weight is capped to 5% and the excess goes to BIL. RWR, TIP and AGG were selected but their momentum is at or below the 1.17% BIL hurdle, so their slots went to BIL (60% of Shield).
Macro: September saw a Treasury yield surge (10Y highest since 2007, 30Y 5.6%), REITs/materials about -7% and gold weakening, while tech and Bitcoin held up.

## Signal 2026-10 (as of 2026-10-30) -> allocation for 2026-11

| # | ETF | Mom % | Vol % | Avg corr | Trend | rM | rV | rC | Score | Weight |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **SCHP** | -0.77 | 4.44 | 0.245 | -2 | 4 | 1 | 4 | 3.001 | 0% |
| 2 | **DBC** | 26.50 | 15.13 | -0.315 | -2 | 1 | 10 | 1 | 3.973 | 20% |
| 3 | **AGG** | -1.25 | 4.91 | 0.355 | -2 | 6 | 2 | 6 | 4.668 | 0% |
| 4 | **VV** | 1.74 | 10.50 | 0.379 | -2 | 3 | 4 | 8 | 4.999 | 20% |
| 5 | **BTC** | 24.80 | 31.35 | 0.229 | -2 | 2 | 12 | 3 | 5.642 | 20% |
| 6 | IGOV | -2.00 | 6.47 | 0.429 | -2 | 8 | 3 | 9 | 6.669 | 0% |
| 7 | VAW | -1.38 | 13.37 | 0.375 | -2 | 7 | 8 | 7 | 7.335 | 0% |
| 8 | EFA | -0.96 | 11.12 | 0.464 | -2 | 5 | 5 | 12 | 7.335 | 0% |
| 9 | RWR | -4.99 | 14.17 | 0.148 | -2 | 11 | 9 | 2 | 7.338 | 0% |
| 10 | IJH | -3.33 | 12.04 | 0.442 | -2 | 9 | 6 | 11 | 8.670 | 0% |
| 11 | IJR | -3.88 | 12.20 | 0.441 | -2 | 10 | 7 | 10 | 9.004 | 0% |
| 12 | EEM | -7.09 | 21.16 | 0.307 | -2 | 12 | 11 | 5 | 9.340 | 0% |

**Momentum hurdle:** 1.21% (SGOV 4-month momentum); selected ETFs at or below it gave their slot to SGOV.

**Cap:** BTC capped at 5% of the portfolio (uncapped 10%); 5% moved to cash.

**Shield (RAAM, 50% of portfolio):** VV 20%, DBC 20%, BTC 20%, SGOV 40%
**Core:** QQQM 50%  ·  trend filter QQQM month-end 284.34 vs 10-month average 278.85 → **ON: held**

**Core & Shield target allocation:** VV 10%, DBC 10%, BTC 5%, SGOV 25%, QQQM 50%

**Context:** Versus the 2026-09 signal, this is the first month on the new Core & Shield rules, so everything is new: QQQM 50% (trend ON), VV, DBC and BTC, and SGOV 25%. SPY, BIL, IBIT and AGG are exits; the sell-only symbols are sold at the 2 Nov rebalance. DBC (momentum +26.5%, correlation -0.31) and BTC (momentum +24.8%) drove their selections; VV rode momentum +1.7%. SCHP and AGG were selected but their momentum is below the 1.21% SGOV hurdle, so their slots went to SGOV, and BTC's 10% was capped to 5%.
Macro: October saw 10Y Treasury yields around 5.15-5.27%, oil volatile near $88-100, equities up while REITs lagged on yields.

## Signal 2026-11 (as of 2026-11-30) -> allocation for 2026-12

| # | ETF | Mom % | Vol % | Avg corr | Trend | rM | rV | rC | Score | Weight |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **AGG** | 0.20 | 5.08 | 0.232 | -2 | 2 | 2 | 3 | 2.333 | 0% |
| 2 | **SCHP** | -0.82 | 4.60 | 0.123 | -2 | 4 | 1 | 2 | 2.334 | 0% |
| 3 | **DBC** | -0.27 | 19.74 | -0.242 | -2 | 3 | 5 | 1 | 3.000 | 0% |
| 4 | **IGOV** | -3.19 | 8.15 | 0.306 | -2 | 6 | 3 | 5 | 4.670 | 0% |
| 5 | **RWR** | -3.63 | 16.45 | 0.342 | -2 | 8 | 4 | 6 | 6.004 | 0% |
| 6 | VAW | 1.58 | 24.25 | 0.474 | -2 | 1 | 9 | 9 | 6.332 | 0% |
| 7 | VV | -1.49 | 24.93 | 0.433 | -2 | 5 | 10 | 8 | 7.668 | 0% |
| 8 | IJH | -3.40 | 22.73 | 0.481 | -2 | 7 | 8 | 10 | 8.337 | 0% |
| 9 | EFA | -4.88 | 20.72 | 0.499 | -2 | 9 | 6 | 12 | 9.005 | 0% |
| 10 | IJR | -4.90 | 22.45 | 0.488 | -2 | 10 | 7 | 11 | 9.338 | 0% |
| 11 | BTC | -7.41 | 45.66 | 0.287 | -2 | 12 | 12 | 4 | 9.340 | 0% |
| 12 | EEM | -6.76 | 37.96 | 0.387 | -2 | 11 | 11 | 7 | 9.673 | 0% |

**Momentum hurdle:** 1.25% (SGOV 4-month momentum); selected ETFs at or below it gave their slot to SGOV.

**Shield (RAAM, 50% of portfolio):** SGOV 100%
**Core:** SGOV 50%  ·  trend filter QQQM month-end 270.85 vs 10-month average 280.42 → **OFF: Core moved to SGOV**

**Core & Shield target allocation:** SGOV 100%

**Context:** Versus 2026-10, the whole portfolio moves to SGOV. QQQM exits because the Core trend filter turned OFF (month-end 270.85 is below its 10-month average of 280.42). VV, DBC and BTC leave the Shield. On momentum, VV (-1.5%), DBC (-0.3%) and BTC (-7.4%) all fell below the 1.25% SGOV hurdle, and VV and BTC also dropped out of the top 5 on volatility. AGG, SCHP, DBC, IGOV and RWR were selected but all are below the hurdle, so every Shield slot went to SGOV. VAW is the only ETF above the hurdle (+1.6%) but ranked 6th. The backtest's normal ranges list 100% cash as a designed outcome (trend off + Shield all cash).
Macro: in November the 10Y was back near 5.15% and firmer rate-hike expectations weighed on stocks (S&P about -3.3% month-to-date by Nov 13). The Aggregate bond index ended a 5-week winning streak, and oil and precious metals fell.

## Signal 2026-12 (as of 2026-12-31) -> allocation for 2027-01

| # | ETF | Mom % | Vol % | Avg corr | Trend | rM | rV | rC | Score | Weight |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **SCHP** | -1.97 | 3.86 | 0.065 | -2 | 3 | 1 | 2 | 2.002 | 0% |
| 2 | **AGG** | -0.99 | 4.26 | 0.130 | -2 | 2 | 2 | 3 | 2.334 | 0% |
| 3 | **RWR** | -0.51 | 13.20 | 0.386 | -2 | 1 | 4 | 7 | 4.001 | 0% |
| 4 | **IGOV** | -6.43 | 7.83 | 0.269 | -2 | 7 | 3 | 5 | 5.006 | 0% |
| 5 | **DBC** | -9.01 | 17.51 | -0.118 | -2 | 10 | 5 | 1 | 5.342 | 0% |
| 6 | VV | -4.29 | 23.79 | 0.444 | -2 | 4 | 9 | 8 | 7.004 | 0% |
| 7 | IJH | -5.08 | 20.00 | 0.498 | -2 | 5 | 7 | 10 | 7.339 | 0% |
| 8 | EFA | -6.37 | 18.24 | 0.498 | -2 | 6 | 6 | 11 | 7.673 | 0% |
| 9 | VAW | -7.04 | 24.23 | 0.485 | -2 | 8 | 10 | 9 | 9.007 | 0% |
| 10 | EEM | -14.32 | 32.53 | 0.374 | -2 | 11 | 11 | 6 | 9.347 | 0% |
| 11 | BTC | -36.41 | 61.55 | 0.259 | -2 | 12 | 12 | 4 | 9.369 | 0% |
| 12 | IJR | -7.88 | 20.60 | 0.507 | -2 | 9 | 8 | 12 | 9.675 | 0% |

**Momentum hurdle:** 1.34% (SGOV 4-month momentum); selected ETFs at or below it gave their slot to SGOV.

**Shield (RAAM, 50% of portfolio):** SGOV 100%
**Core:** SGOV 50%  ·  trend filter QQQM month-end 272.84 vs 10-month average 282.33 → **OFF: Core moved to SGOV**

**Core & Shield target allocation:** SGOV 100%

**Context:** No allocation change versus 2026-11: the portfolio stays 100% SGOV, with no entries or exits. The same five ETFs were selected (SCHP, AGG, RWR, IGOV, DBC; only the order changed), and all have negative momentum, below the 1.34% SGOV hurdle, so every Shield slot goes to SGOV. All 12 candidates are below the hurdle this month. The Core stays OFF because QQQM's month-end 272.84 is below its 10-month average of 282.33.
Macro: Treasuries gained and oil fell in the week to Dec 11, then yields and oil rose in the week to Dec 18 on hawkish Fed-speak; the dollar was strong. Research was limited (page fetches blocked).
