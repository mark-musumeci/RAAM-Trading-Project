# Monthly Review

One section per month, newest first. Written by `/monthly-review` from `scripts/raam.py review`.
Compares RAAM (paper account) against SPY and the equal-weight 7Twelve portfolio.

## 2026-11
First month of the new design (QQQM trend Core + Shield, from the 2026-11-02 rebalance). This is checkpoint 1 ("does the new design run?": O1-O8 for November).

| Portfolio | Return % | Core & Shield minus it |
|---|---|---|
| Core & Shield (account, `review`) | -5.45 | n/a |
| 60/40 (headline) | -1.74 | -3.71 |
| 30/70 | -0.77 | -4.68 |
| SPY | -3.02 | -2.43 |
| Equal-weight 7Twelve | -3.74 | -1.71 |

- **Data caveat:** three account figures disagree. The review uses Alpaca history, $101,024.89 -> $94,804.12 (the same suspect start baseline as October; the 10-30 health equity was $100,300.91). Weights x ETF returns sum to about -5.06%. The PDF report said -4.78%. Treat -5.45% as an upper bound on the loss and leave it unreconciled; nothing was acted on.
- **Core vs Shield (estimates from targets):** Core (QQQM, trend ON) -4.74%; Shield (RAAM) -7.82%.
- **Allocation held and ETF returns:** QQQM 50% (-4.74%), SGOV 25% (+0.31%), VV 10% (-3.00%), DBC 10% (-12.62%), BTC 5% (-24.09%).
- **Contributors (weight x return):** best SGOV +0.08 pp; worst QQQM -2.37 pp, DBC -1.26 pp, BTC -1.20 pp, VV -0.30 pp.
- **Observations:**
  - The Shield's momentum leaders reversed. DBC (Oct momentum +26.5%) and BTC (+24.8%) were the month's two worst ETFs, while RWR (+2.1%, not held, below the hurdle) was the best. The momentum rank dominated the picks, so the Shield did worse than the Core.
  - Cash substitution worked as designed. SCHP and AGG were picked but sat below the 1.21% SGOV hurdle, so 40% of the Shield was in SGOV. In hindsight AGG made +0.19% and SCHP -0.82%, so the substitution cost nothing.
  - The BTC 5% cap held: a -24% month cost about 1.2 pp, in line with the stress test ("Bitcoin -80% about -3 pp extra").
  - The Core trend filter was ON all month (a monthly filter can't react within the month). It turned OFF at the 11-30 close, and the 12-01 rebalance moved everything to 100% SGOV.
- **Versus history:**
  - Return -5.45% is **unusual**: outside the -4%..+4% band that holds 81% of months, but inside the extremes (-8.8% / +9.1%).
  - Cash is **normal**: 25% SGOV during the month vs a 26% average. The move to 100% SGOV for December is a designed outcome.
  - Drawdown is **normal**: -5.8% at month-end and -9.5% at the intra-month low (11-20), vs a worst month-end of -11.7%.
- **Hypotheses:**
  - One down month for 60/40 in which C&S lost about 314% of 60/40's loss (norm 72%) is evidence against the defence claim. It is one month, and the defence is meant to come from the trend filter and cash test, which only acted at month-end.
  - The robustness finding "momentum-only defends much worse" fits: the picks that hurt most (DBC, BTC) were momentum-ranked, high-volatility picks.
- **Scorecard (O1-O8; B1-B5 n/a, they start from the 3rd month of the new design):**
  - O1 PASS: the 2026-11-30 signal was saved on the last trading day, after the RESEARCH-LOG entry (the 10-30 signal for November was also on time).
  - O2 **FAIL**: the 11-02 rebalance ran on the first trading day, but the first attempt halted with an AGG sell `error: HTTPError` (403 insufficient qty, a rounding bug), so not every order was `filled`. The code was fixed (`15740e0`) and an owner-sanctioned retry filled 9 of 9 the same day. The 12-01 rebalance filled 5 of 5.
  - O3 PASS: 20 of 20 trading days had a close health run pushed to main (100%).
  - O4 PASS: 1 halt (11-02), and its reason is known (rounding bug, diagnosed and fixed the same day), so it is not unexplained. Its cost is charged to O2.
  - O5 PASS: the November report was posted 2026-11-30 (commit `c776fdf`).
  - O6 PASS: on 11-02 the value-weighted average was -3.2 bps (|avg| 3.8 bps) and the largest single order was |20.5| bps (BTC buy, a favourable fill). The 12-01 rebalance (December's) was +3.9 bps, with the largest single order |22.4| bps (BTC sell, favourable).
  - O7 PASS: after the 11-02 rebalance the largest drift was QQQM -0.48 pp.
  - O8 PASS: BTC was 4.98% after the 11-02 rebalance, and 0% from 12-01.
  - Checkpoint 1: 7 of 8 pass. O2 is an operational fix (already made), with no strategy change.

**Shadow variants (Nov, 11-02 to 12-01 open):** Live model -4.77%, Previous live (60/40 Core) -3.29%, No Bitcoin -3.63%, Core 50% SPY -3.86%, Core 40/10 -3.57%, Bitcoin satellite -4.63%, + Gold -4.73%, 60/40 -1.99%; Live account -5.45%. Live account minus Live model: **-0.68 pp** (B4 evidence; the threshold is a 0.3 pp average). Part of the gap is the account-return measurement noted above: the weights-based figure (-5.06%) would put the gap at about -0.3 pp. Since start: Live model -4.66%, 60/40 -1.22%, Live account -4.59%. Facts only.

## 2026-10
First invested month, run under the previous design (fixed 60/40 Core; SPY 30, AGG 20, BIL 35, DBC 10, IBIT 5). Counts toward O1-O8 only (checkpoint 0); the 12-month evaluation of the new Core starts at the 2026-11-02 rebalance.

| Portfolio | Return % | Core & Shield minus it |
|---|---|---|
| Core & Shield (account, `review`) | 1.03 | n/a |
| 60/40 (headline) | 0.37 | +0.65 |
| 30/70 | 1.33 | -0.31 |
| SPY | -0.91 | +1.93 |
| Equal-weight 7Twelve | 0.44 | +0.58 |

- **Data caveat:** the review's 1.03% uses Alpaca portfolio history ($100,000.00 -> $101,024.89), but the 2026-10-30 health run recorded equity of $100,300.91, and the weights x ETF returns below sum to only about +0.29%. The shadow log's "Live account" for Oct is +0.27%. The first number is probably distorted by the history endpoint (start-of-month cash baseline / end-of-day point). Treat it as unreconciled; not acted on. The PDF report said C&S +0.3% vs 60/40 +0.4%.
- **Core vs Shield (estimates from targets):** Core (60/40 sleeve) +0.37%; Shield -0.67%.
- **Allocation held and ETF returns:** SPY 30% (-0.91%), AGG 20% (+2.29%), BIL 35% (+0.35%), DBC 10% (+3.99%), IBIT 5% (-8.41%).
- **Contributors (weight x return):** best AGG +0.46 pp, DBC +0.40 pp; worst IBIT -0.42 pp, SPY -0.27 pp.
- **Observations:** the defensive tilt worked as designed (BIL 35%, AGG and DBC up while SPY and IBIT fell). IBIT's drop (-8.4%) cost about 0.42 pp, so the 5% cap limited that loss. QQQM, the incoming Core, fell -6.66% in October and EEM -8.61%. No cash-substitution anomaly noted.
- **Versus history (previous-design norms):** return within the normal -3%..+3% band; BIL 35% above the 16% average but within the 50% max; drawdown about -0.8% at month-end, normal.
- **Hypotheses:** none strong. A single month is noise.
- **Scorecard (O1-O8, previous Core):**
  - O1 PASS: signal 2026-09-30 saved, research logged first (2026-10-30 signal and research also done).
  - O2 PASS: 5 of 5 orders filled on 2026-10-01.
  - O3 PASS: daily health runs pushed to main every trading day in the month.
  - O4 PASS: 0 unexplained halts in October.
  - O5 PASS: report posted 2026-10-30 (commit `4bee3db`).
  - O6 PASS: Oct-1 slippage: avg ~1.7 bps, max single 10.5 bps (IBIT).
  - O7 PASS: all holdings within 0.27 pp of target after the 10-01 rebalance.
  - O8 PASS: IBIT 5.00% at the rebalance.
  - B1-B5: n/a (start from the 3rd month).
- **November pre-note (belongs to the 11-02 rebalance; scored in the December review):** the first attempt halted with an AGG sell rejected (403 insufficient qty, 0 fills). A fix (exact fractional exit) was committed and an owner-sanctioned retry filled 9 of 9 orders. Fills had avg slippage -3.2 bps and max single |20.5| bps (BTC buy, a favourable fill). This is a candidate O4/O6 discussion for December.

**Shadow variants (Oct, to 2026-11-02):** Live model +0.20%, No Bitcoin +0.45%, Core 50% SPY -0.48%, Core 40/10 -0.14%, Bitcoin satellite +0.08%, 60/40 +0.66%; Live account +0.27%. Live account minus Live model: +0.07 pp (B4 evidence). Since start: Live model -1.17%, 60/40 +0.06%, Live account -0.84%. Facts only.

## 2026-09
Pre-inception month: the account held cash only (first rebalance executed 2026-10-01), so Core & Shield was 0.00% and no comparison is meaningful.

| Portfolio | Return % | Core & Shield minus it |
|---|---|---|
| Core & Shield (cash, not invested) | 0.00 | n/a |
| 60/40 (headline) | -1.24 | n/a (not invested) |
| 30/70 | -1.92 | n/a |
| SPY | -0.33 | n/a |
| Equal-weight 7Twelve | -2.04 | n/a |

- **Core vs Shield:** Core est. -1.24%; Shield est. n/a (not invested).
- **Allocation held:** none (cash). Targets from the 2026-09 signal, executed 2026-10-01: SPY 30, AGG 20, BIL 35, DBC 10, IBIT 5.
- **ETF returns (Sep):** best IBIT +5.98%, DBC +3.26%, BIL +0.29%; worst VAW -7.39%, IJR -5.53%, RWR -5.49%. Targets chose DBC and IBIT (the two best) with BIL 35%.
- **Observations:** broad weakness (equities and bonds both down; AGG -2.6%), a pattern where cash and commodities lead. The model went defensive (BIL 35%, within the 50% max) as designed. IBIT was picked and hit the 5% cap.
- **Versus history:** return n/a; BIL 35% is above the 16% average but below the 50% max (normal for a weak market); drawdown 0.0% (normal).
- **Hypotheses:** none; no invested month to evaluate.
- **Scorecard (O1-O8):**
  - O1 PASS: signal saved 2026-09-30, research logged first.
  - O2 PASS: 5 of 5 orders filled on 2026-10-01.
  - O3 PASS: daily health runs pushed to main.
  - O4 PASS: 0 unexplained halts.
  - O5 PASS: report posted 2026-09-30 (git log: report commit).
  - O6 PASS: value-weighted avg |slippage| ~1.7 bps; max single order 10.5 bps (IBIT).
  - O7 PASS: all holdings within 0.27 pp of target after the rebalance.
  - O8 PASS: IBIT 5.00%.
  - B1-B5: n/a (start from the 3rd month).
