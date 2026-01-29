# 2026 Execution Runbook (TFSA + RRSP) — Dollar-Math, Rules, Schedules
Prepared: Jan 26, 2026  
Strategy source (locked): `portfolio-actions/investment-consolidation-2026.md`

This is a **mechanical execution plan**. It encodes the strategy into **explicit cashflows + deterministic rules** so you can run it month-by-month with minimal discretion.

**This version is intentionally simplified for execution.**  
Details (formulas, edge-case mechanics) are kept in the **Appendix** so the main body stays usable month-to-month.

---

## 0) Locked Inputs (Truths)

### 0.1 Accounts (starting point)

**TFSA (now):**
- Total equity: **$55,082.13 CAD**
- Market value: **$52,637.06 CAD**
- Cash: **$2,445.07 CAD**

**RRSP (now):**
- Cash only: **$3,300.00 CAD**

### 0.2 Inflows (starting Feb 2026)

**TFSA**
- **$25,000.00 CAD** one-time deposit at **start of Feb 2026**
- **$1,500.00 CAD / month** (Feb–Dec 2026)

**RRSP**
- **$11,000.00 CAD** one-time deposit in **Feb 2026**
- **$1,500.00 CAD / month** (Feb–Dec 2026)

### 0.3 What sells / what stays

**Never sell (locked):**
- `BTCC.B.TO`
- `XEG.TO`

**Gold consolidation (allowed, 1-time):**
- Sell `CGL.TO` and buy `MNT.TO` (same-day swap; **net cash impact ≈ $0**)

**Everything else in TFSA:**
- Sell (staged Feb–Apr 2026)

### 0.4 Buffer rule (locked)

- **TFSA cash buffer:** target **5% of TFSA equity** at month-end.
- **RRSP:** **no idle cash** (invest CAD immediately into `DLR.TO`; invest USD immediately into `VTI/SCHD/DGRO` after each quarterly conversion).

---

## 1) Derived 2026 TFSA Cash Plan (Balances Reconcile)

**Currency note (TFSA):** Questrade may show CAD and USD cash separately.  
Throughout this document, “TFSA cash” means **CAD-equivalent total cash**.

### 1.1 Sell proceeds used in this plan

From `portfolio-actions/investment-consolidation-2026.md`, your TFSA “sell list” converts to:
- Total sellable proceeds (CAD-equivalent): **$5,314.66**
- Staged evenly over Feb–Apr:
  - Feb sells: **$1,771.55**
  - Mar sells: **$1,771.55**
  - Apr sells: **$1,771.56**

### 1.2 Month-end TFSA cash targets (5% buffer)

Targets used for reconciliation:
- **Jun 2026 target cash:** **$4,379.11** (Phase A ends)
- **Dec 2026 target cash:** **$4,829.11**

Full month-by-month targets are in Appendix A.

### 1.3 TFSA buy budgets (the “excess cash absorption” math)

This plan uses the two locked phases (updated to extend Phase A through June):

- **Phase A (Feb–Jun):** invest down excess cash while staging sells (Feb–Apr)  
  - Feb total buys: **$7,176.12**
  - Mar total buys: **$7,176.12**
  - Apr total buys: **$7,176.12**
  - May total buys: **$7,176.12**
  - Jun total buys: **$7,176.14** (slightly higher so Jun ends exactly at the 5% buffer)

- **Phase B (Jul–Dec):** steady-state automation  
  - Each month: from the **$1,500** deposit, keep **$75** to grow the 5% buffer and invest **$1,425**.

**Reconciliation check:** total TFSA buys (Feb–Dec)  
`= (4 × 7,176.12) + 7,176.14 + (6 × 1,425.00) = $44,430.62`.

---

## A) Month-by-Month TFSA Execution Table (Feb–Dec 2026)

**How to read this:**  
For each month, the equation holds:

`Ending cash = Starting cash + inflows + planned sells − planned buys`

> Note on execution at Questrade: buys are share-based. For each ETF, buy `floor(planned_dollars / current_price)` shares. (Share-rounding + buffer handling are in Section G / Appendix C.)

| Month | Starting TFSA cash (CAD‑equivalent) | TFSA inflows | Planned sells | Planned buys (CAD) | Ending TFSA cash (CAD‑equivalent) |
|---|---:|---:|---:|---|---:|
| **Feb 2026** | 2,445.07 | 25,000.00 + 1,500.00 | 1,771.55 | **Total 7,176.12** (3 tranches)<br>XEQT 2,518.82<br>XIC 1,887.32<br>ZRE 882.66<br>VDY 1,255.82<br>VRE 631.50 | 23,540.50 |
| **Mar 2026** | 23,540.50 | 1,500.00 | 1,771.55 | **Total 7,176.12** (3 tranches)<br>XEQT 2,518.82<br>XIC 1,887.32<br>ZRE 882.66<br>VDY 1,255.82<br>VRE 631.50 | 19,635.93 |
| **Apr 2026** | 19,635.93 | 1,500.00 | 1,771.56 | **Total 7,176.12** (3 tranches)<br>XEQT 2,518.82<br>XIC 1,887.32<br>ZRE 882.66<br>VDY 1,255.82<br>VRE 631.50 | 15,731.37 |
| **May 2026** | 15,731.37 | 1,500.00 | 0.00 | **Total 7,176.12** (3 tranches)<br>XEQT 2,518.82<br>XIC 1,887.32<br>ZRE 882.66<br>VDY 1,255.82<br>VRE 631.50 | 10,055.25 |
| **Jun 2026** | 10,055.25 | 1,500.00 | 0.00 | **Total 7,176.14** (3 tranches)<br>XEQT 2,518.83<br>XIC 1,887.32<br>ZRE 882.67<br>VDY 1,255.82<br>VRE 631.50 | 4,379.11 |
| **Jul 2026** | 4,379.11 | 1,500.00 | 0.00 | **Total 1,425.00 (single early-month buy)**<br>XEQT 500.18<br>XIC 374.78<br>ZRE 175.28<br>VDY 249.38<br>VRE 125.38 | 4,454.11 |
| **Aug 2026** | 4,454.11 | 1,500.00 | 0.00 | **Total 1,425.00 (single early-month buy)**<br>XEQT 500.18<br>XIC 374.78<br>ZRE 175.28<br>VDY 249.38<br>VRE 125.38 | 4,529.11 |
| **Sep 2026** | 4,529.11 | 1,500.00 | 0.00 | **Total 1,425.00 (single early-month buy)**<br>XEQT 500.18<br>XIC 374.78<br>ZRE 175.28<br>VDY 249.38<br>VRE 125.38 | 4,604.11 |
| **Oct 2026** | 4,604.11 | 1,500.00 | 0.00 | **Total 1,425.00 (single early-month buy)**<br>XEQT 500.18<br>XIC 374.78<br>ZRE 175.28<br>VDY 249.38<br>VRE 125.38 | 4,679.11 |
| **Nov 2026** | 4,679.11 | 1,500.00 | 0.00 | **Total 1,425.00 (single early-month buy)**<br>XEQT 500.18<br>XIC 374.78<br>ZRE 175.28<br>VDY 249.38<br>VRE 125.38 | 4,754.11 |
| **Dec 2026** | 4,754.11 | 1,500.00 | 0.00 | **Total 1,425.00 (single early-month buy)**<br>XEQT 500.18<br>XIC 374.78<br>ZRE 175.28<br>VDY 249.38<br>VRE 125.38 | 4,829.11 |

**Gold consolidation note (operational, not in the cash math above):**
- In any of Feb–Jun: sell `CGL.TO` and buy `MNT.TO` with the same proceeds (same day). This is treated as **net $0 cash** (it swaps one gold wrapper for another).

---

## B) Phase A (Feb–Jun 2026): Simple Execution Rules

Use this as your “do the thing” section in Phase A:
- **3 buy days/month:** 2nd / 10th / 18th business day.
- **Sells (Feb–Apr only):** on the **2nd business day**, sell from the sell-list in fixed order until you hit that month’s sell target (Appendix B).
- **Buys (Feb–Jun):** on each of the 3 buy days, invest **1/3 of the month’s ETF dollar plan** using the same ETF split shown in the month table (Section A).
- **Share calculation:** for each ETF order, buy `floor(planned_dollars / current_price)` shares.
- **If anything is short due to rounding:** leftover cash carries forward; buffer enforcement wins (Appendix C).

### B.6 TFSA USD sale proceeds (optional) — deterministic conversion to CAD

This is optional because Phase A buys are funded primarily by the $25k CAD deposit, but it keeps the TFSA cleaner.

Rule (once per month in Phase A, on the **late tranche day**):
1. If TFSA **USD cash ≥ $500 USD**, buy `DLR.U.TO` with all available USD cash.
2. Immediately request journaling: `DLR.U.TO` → `DLR.TO` (same share count).
3. When the journal completes, sell `DLR.TO` to generate CAD cash.
4. Add the resulting CAD to the **next month’s** buy budget (do not change the current month’s planned buys).

---

## C) Phase B (Jul 2026 onward): Steady-State Automation

### C.1 Monthly automation (single buy day)

Each month (Jul–Dec 2026), on the **2nd business day**:

1. Deposit arrives: **$1,500.00**
2. Reserve **$75.00** into cash buffer growth (this keeps buffer tracking 5%).
3. Invest the remaining **$1,425.00** using the fixed split below.

### C.2 Fixed buy amounts (CAD) — no intra-month decisions

Buy exactly these planned dollar amounts (then convert to shares using `shares = floor(dollars / price)`):

| ETF | Monthly planned buy (CAD) |
|---|---:|
| XEQT | 500.18 |
| XIC | 374.78 |
| ZRE | 175.28 |
| VDY | 249.38 |
| VRE | 125.38 |
| **Total** | **1,425.00** |

### C.3 Buffer enforcement at month-end (hard rule)

At month-end, check TFSA cash vs the target from Section 1.2 for that month:
- If `cash_end < target_cash_end`: reduce next month’s buys by `(target_cash_end − cash_end)` and leave that amount in cash.
- If `cash_end > target_cash_end`: invest `(cash_end − target_cash_end)` into `XEQT` on the next buy day.

### C.4 Distributions / DRIP handling (whole-share DRIP; simple rule)

- Distributions do **not** count toward the 5% cash buffer.
- Distributions accumulate in a **DRIP Sweep Cash** bucket per ETF.
- On the next scheduled buy day, for each ETF, buy whole shares using `floor(DRIP_cash / price)` and keep the remainder in that ETF’s DRIP Sweep Cash.

---

## D) Market Drawdown Override (Quick Reference)

This is the same logic as before, but condensed for execution. Trigger math is in Appendix D.

**Trigger (checked at month-end, applies next month):**
- If **TSX or S&P 500** is **≤ −15%** from its **6‑month high** → override **ON**
- Resume normal when **both** recover to **≥ −10%** from 6‑month highs → override **OFF**

**Override split (apply to that month’s TFSA buy budget):**

| ETF | Override % |
|---|---:|
| XEQT | 38% |
| XIC | 32% |
| ZRE | 10% |
| VDY | 12% |
| VRE | 8% |

**Cap rule:** `VDY + VRE` must be **≤ 18% of TFSA**; if the cap would be exceeded, redirect overflow into **XEQT** (Appendix D).

---

## E) DRIP (Questrade, Whole-Share Only) — Minimal Runbook

### E.1 Definitions used (locked)

Assumptions (locked per request):
- Broker: **Questrade**
- DRIP: **whole-share only**
- DRIP enabled immediately for all eligible ETFs

Whole-share DRIP “qualification” (planning heuristic):
- Quarterly payer: `shares_required ≈ ceil(4 / yield)`
- Monthly payer: `shares_required ≈ ceil(12 / yield)`

### E.2 DRIP qualification (planning snapshot only)

Yield/price are **planning snapshots** (see Assumptions section). “Qualified” is **as of Feb 2026 start**.

| Holding | Acct | Dist | Yield (assumed) | Price used | Shares for 1-share DRIP | Capital required | Qualified now? |
|---|---|---|---:|---:|---:|---:|---|
| XEG.TO | TFSA | Quarterly | 3.72% | $20.72 CAD | 108 | $2,237.76 | **Yes** (162 sh) |
| XEQT | TFSA | Quarterly | 1.63% | $41.14 CAD | 246 | $10,122.44 | No |
| XIC | TFSA | Quarterly | 2.19% | $53.10 CAD | 183 | $9,717.30 | No |
| ZRE | TFSA | Monthly | 4.75% | $23.76 CAD | 253 | $6,011.28 | No |
| VDY | TFSA | Monthly | 3.8% | $63.22 CAD | 316 | $19,977.52 | No |
| VRE | TFSA | Monthly | 3.8% | $33.28 CAD | 316 | $10,516.48 | No |
| MNT.TO | TFSA | None | N/A | $79.65 CAD | N/A | N/A | N/A |
| BTCC.B.TO | TFSA | None | N/A | $16.85 CAD | N/A | N/A | N/A |
| SCHD | RRSP | Quarterly | 3.65% | $28.70 USD | 110 | $3,157.00 | No |
| DGRO | RRSP | Quarterly | 2.04% | $71.19 USD | 197 | $14,024.43 | No |
| VTI | RRSP | Quarterly | 1.10% | $340.56 USD | 364 | $123,963.84 | No |

### E.3 DRIP qualification timeline (based on THIS runbook)

Interpretation rules:
- “Normal” = follow Sections A–C only.
- “Drawdown” = override applied for 1–2 months as defined in the table note (Appendix D has the full mechanics).
- DRIP does **not** change the allocation plan.

| Holding | Dist | Normal ETA to qualify | ETA with 1 drawdown month | ETA with 2 drawdown months |
|---|---|---|---|---|
| XEG.TO | Quarterly | **Already** | **Already** | **Already** |
| XEQT | Quarterly | **Jun 2026** | **May 2026** | **May 2026** |
| XIC | Quarterly | **Aug 2026** | **Jun 2026** | **Jun 2026** |
| ZRE | Monthly | **Apr 2027** | **May 2027** | **May 2027** |
| VDY | Monthly | **Sep 2032** (~6.5y) | **Aug 2032** (~6.5y) | **Jul 2032** (~6.5y) |
| VRE | Monthly | **Nov 2032** (~6.5y) | **Nov 2032** (~6.5y) | **Oct 2032** (~6.5y) |
| SCHD | Quarterly | **Q4 2026** | Q4 2026 | Q4 2026 |
| DGRO | Quarterly | **Q3 2037** (>5y) | Q3 2037 | Q3 2037 |
| VTI | Quarterly | **Q2 2038** (>5y) | Q2 2038 | Q2 2038 |

---

## F) RRSP Execution Playbook (Quarterly Norbert’s Gambit)

### F.1 Monthly rule (RRSP never idle in cash)

On the **1st business day after each RRSP deposit**:
- Buy `DLR.TO` with **all available CAD cash** (use `shares = floor(CAD_cash / price_DLR)`).
- Leave only unavoidable remainder (< 1 share).

### F.2 Quarterly checklist (repeatable)

**Quarter-end conversion dates (2026):**
- Q1: **Mar 31, 2026**
- Q2: **Jun 30, 2026**
- Q3: **Sep 30, 2026**
- Q4: **Dec 31, 2026**

Checklist (each quarter):
1. Ensure all CAD contributions for the quarter are already in `DLR.TO`.
2. On quarter-end date, request journaling: `DLR.TO` → `DLR.U.TO` (for all shares).
3. When the journal completes (typically 1–2 business days):
   - Sell `DLR.U.TO` (generates USD cash).
   - Immediately buy USD ETFs using the split below.
4. Sweep any leftover USD (from share rounding) in this order to minimize idle USD:
   - Buy `VTI` with `floor(USD_leftover / price_VTI)`
   - Then buy `SCHD` with `floor(USD_leftover / price_SCHD)`
   - Then buy `DGRO` with `floor(USD_leftover / price_DGRO)`

### F.3 Dollar allocation (USD) after each quarterly conversion

Split rule (locked):
- `VTI` **75%**
- `SCHD` **15%**
- `DGRO` **10%**

Planning FX assumption: **1 USD = 1.35 CAD**.

| Quarter | CAD contributions converted | USD available (assumed) | VTI (75%) | SCHD (15%) | DGRO (10%) |
|---|---:|---:|---:|---:|---:|
| **Q1 (Feb–Mar)** | 17,300.00 | 12,814.81 | 9,611.11 | 1,922.22 | 1,281.48 |
| **Q2 (Apr–Jun)** | 4,500.00 | 3,333.33 | 2,500.00 | 500.00 | 333.33 |
| **Q3 (Jul–Sep)** | 4,500.00 | 3,333.33 | 2,500.00 | 500.00 | 333.33 |
| **Q4 (Oct–Dec)** | 4,500.00 | 3,333.33 | 2,500.00 | 500.00 | 333.33 |

**If actual USD differs from the table:** ignore the table row and apply the same 75/15/10 split to the **actual USD proceeds**, then sweep leftover USD using the order in Section F.2 step 4.

### F.4 RRSP month-by-month CAD cash table (Feb–Dec 2026)

Rule applied: each month’s RRSP CAD cash is immediately used to buy `DLR.TO`, so ending CAD cash is ~0 (only unavoidable “< 1 share” remainder may remain).

| Month | Start RRSP CAD cash | RRSP inflows | DLR.TO buy (CAD) | End RRSP CAD cash |
|---|---:|---:|---:|---:|
| Feb 2026 | 3,300.00 | 11,000.00 + 1,500.00 | 15,800.00 | 0.00 |
| Mar 2026 | 0.00 | 1,500.00 | 1,500.00 | 0.00 |
| Apr 2026 | 0.00 | 1,500.00 | 1,500.00 | 0.00 |
| May 2026 | 0.00 | 1,500.00 | 1,500.00 | 0.00 |
| Jun 2026 | 0.00 | 1,500.00 | 1,500.00 | 0.00 |
| Jul 2026 | 0.00 | 1,500.00 | 1,500.00 | 0.00 |
| Aug 2026 | 0.00 | 1,500.00 | 1,500.00 | 0.00 |
| Sep 2026 | 0.00 | 1,500.00 | 1,500.00 | 0.00 |
| Oct 2026 | 0.00 | 1,500.00 | 1,500.00 | 0.00 |
| Nov 2026 | 0.00 | 1,500.00 | 1,500.00 | 0.00 |
| Dec 2026 | 0.00 | 1,500.00 | 1,500.00 | 0.00 |

**RRSP CAD cash reconciliation (Feb–Dec 2026):**
- Start cash: **$3,300.00**
- Total inflows: **$11,000.00 + (11 × $1,500.00) = $27,500.00**
- Total DLR buys: **$30,800.00**
- End cash: `3,300.00 + 27,500.00 − 30,800.00 = 0.00` ✅

---

## G) Exception Handling (Reference)

Execution principle: **buffer enforcement wins**, then you follow the plan.  
See Appendix C for the full deterministic rule set for buffer shortfalls, rounding leftovers, late sells, and distribution timing.

### G.1 If TFSA cash buffer would drop below 5%

Rule:
- Let `TargetCash` be the month-end value from Section 1.2.
- If executing planned buys would make `EndingCash < TargetCash`:
  - Reduce that month’s buys by exactly `(TargetCash − EndingCash)` and leave it as cash.
  - Reduce buys starting from the **lowest priority** ETF (reverse of priority list): `VRE → VDY → ZRE → XIC → XEQT`.

### G.2 If markets rally sharply and weights drift

Rule:
- Do not sell for drift control (Bitcoin/XEG are already “no-buy” and will self-correct via dilution).
- Continue executing Sections A–C as written unless the drawdown override is ON (Section D).

### G.3 If distributions arrive mid-month

Rule:
- Distributions are not part of the 5% buffer.
- Add them to **DRIP Sweep Cash** (Section C.4).
- Reinvest on the next scheduled buy day using the DRIP Sweep rules.

### G.4 If sells lag (or settle later than expected)

Rule:
- Phase A buys do not depend on sells (Feb has ample cash), so:
  - Execute the planned buys on schedule.
  - If a sell has not completed by month-end, carry the sell target forward and execute it at the next month’s early tranche.

### G.5 If sells complete early (proceeds higher/faster than expected)

Rule:
- Do not increase monthly buy totals.
- Excess cash simply sits in TFSA cash until the next scheduled tranche, then is invested by the normal tranche plan.

### G.6 If a planned ETF buy dollar amount cannot be matched due to share rounding

Rule (deterministic):
- Buy `floor(D / P)` shares for that ETF (Section B.5).
- Any leftover dollars remain as cash and are invested at the **next tranche** into the **highest priority** ETF (`XEQT`) unless Section G.1 forces buffer repair.

---

## H) Visual Money-Flow Diagrams (Text-Based)

### H.1 TFSA (Phase A + Phase B + drawdown branch)

```text
┌─────────────────────────────────────────────┐
│                    TFSA                      │
│ Start cash (CAD-eq): $2,445.07               │
└───────────────────────────┬─────────────────┘
                            │ +$25,000 (Feb)
                            │ +$1,500/mo (Feb–Dec)
                            │ +staged sells (Feb–Apr)
                            v
┌─────────────────────────────────────────────┐
│               TFSA Cash Pool                 │
│ Month-end target cash: 5% of TFSA equity     │
└───────────────┬─────────────────────────────┘
                │
                │ Month-end check (prior month):
                │ TSX or S&P ≤ -15% from 6m high?
                v
        ┌───────────────────┐
        │ Drawdown override? │
        └───────┬─────┬─────┘
                │No   │Yes
                │     │
                v     v
┌──────────────────────────┐   ┌──────────────────────────┐
│ Normal routing            │   │ Override routing          │
│ Phase A (Feb–Jun):        │   │ Apply to that month buys: │
│  - 3 buy days/month       │   │  XEQT 38% / XIC 32%       │
│  - invest 1/3 each day    │   │  ZRE 10% / VDY 12% / VRE 8%│
│ Phase B (Jul–Dec):        │   │ Cap VDY+VRE ≤ 18% TFSA     │
│  - 2nd biz day buy only   │   └──────────────────────────┘
└───────────────┬──────────┘
                │
                v
┌─────────────────────────────────────────────┐
│ ETF Buckets: XEQT / XIC / ZRE / VDY / VRE    │
│ Share orders: shares = floor(dollars / price)│
└─────────────────────────────────────────────┘
```

### H.2 RRSP (Monthly DLR + quarterly conversion)

```text
┌──────────────────────────────┐
│             RRSP             │
└───────────────┬──────────────┘
                │ CAD deposits (Feb–Dec)
                v
┌──────────────────────────────┐
│ Immediate action (each deposit)│
│ Buy DLR.TO with all CAD cash   │
└───────────────┬──────────────┘
                │ Quarter-end (Mar/Jun/Sep/Dec)
                v
┌──────────────────────────────┐
│ Journal DLR.TO → DLR.U.TO     │
└───────────────┬──────────────┘
                │ When journal completes
                v
┌──────────────────────────────┐
│ Sell DLR.U.TO → USD cash      │
└───────────────┬──────────────┘
                │ Buy USD ETFs immediately:
                │ 75% VTI / 15% SCHD / 10% DGRO
                v
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ VTI bucket    │  │ SCHD bucket   │  │ DGRO bucket   │
└──────────────┘  └──────────────┘  └──────────────┘
```

---

## I) One-Page Monthly Checklist (Mechanical)

### TFSA — Feb–Jun (Phase A)
- **2nd business day:** (Feb–Apr only) execute sells until that month’s sell target is reached (Appendix B), then execute **1/3** of that month’s ETF buys (Section A).
- **10th business day:** execute **1/3** of that month’s ETF buys (Section A).
- **18th business day:** execute the final **1/3** of that month’s ETF buys (Section A).
- Once (any day Feb–Jun): `CGL.TO → MNT.TO` consolidation swap.

### TFSA — Jul–Dec (Phase B)
- **2nd business day:** deposit +$1,500 → keep $75 as buffer growth → buy $1,425 split (Section C.2).
- **Month-end:** enforce buffer with Section C.3.
- **Month-end:** apply drawdown check for next month (Section D).

### RRSP — Every month
- **1st business day after deposit:** buy `DLR.TO` with all CAD.

### RRSP — Quarter-end conversions (Mar 31 / Jun 30 / Sep 30 / Dec 31)
- Journal `DLR.TO → DLR.U.TO` for all shares.
- When journal completes: sell `DLR.U.TO`, then buy `VTI/SCHD/DGRO` in 75/15/10 split, sweep leftover USD in order `VTI → SCHD → DGRO`.

---

## J) Assumptions (Reference Tables)

### J.1 CAD holdings (TFSA) — planning snapshots

| Ticker | Price used (CAD) | Yield used | MER/Fee |
|---|---:|---:|---:|
| BTCC.B.TO | 16.85 | N/A | ~1.49% |
| XEG.TO | 20.72 | 3.72% | 0.61% |
| MNT.TO | 79.65 | N/A | 0.35% fee |
| XEQT | 41.14 | 1.63% | 0.20% |
| XIC | 53.10 | 2.19% | ~0.06% |
| VDY | 63.22 | 3.8% | 0.22% |
| ZRE | 23.76 | 4.75% | 0.61% |
| VRE | 33.28 | 3.8% | 0.39% |

### J.2 USD holdings (RRSP) — planning snapshots

| Ticker | Price used (USD) | Yield used | MER |
|---|---:|---:|---:|
| VTI | 340.56 | 1.10% | 0.03% |
| SCHD | 28.70 | 3.65% | 0.06% |
| DGRO | 71.19 | 2.04% | 0.08% |

**Norbert’s Gambit planning FX:** **1 USD = 1.35 CAD**.

---

## K) Reconciliation Confirmation (Math Balances)

TFSA cash reconciliation (Feb–Dec 2026), from Section A:
- Start cash (Feb): **$2,445.07**
- Total inflows (TFSA): **$25,000 + (11 × $1,500) = $41,500.00**
- Total planned sells: **$5,314.66**
- Total planned buys: **$44,430.62**
- End cash (Dec): `2,445.07 + 41,500.00 + 5,314.66 − 44,430.62 = 4,829.11` → **$4,829.11** ✅

---

## Appendix A) Month-by-month TFSA 5% cash targets (for buffer enforcement)

These targets are purely arithmetic, based on TFSA equity increasing only by deposits (market moves ignored for planning):

| Month-end | TFSA equity basis (CAD) | 5% cash target (CAD) |
|---|---:|---:|
| Feb 2026 | 55,082.13 + 25,000 + 1,500 = 81,582.13 | 4,079.11 |
| Mar 2026 | + 1,500 = 83,082.13 | 4,154.11 |
| Apr 2026 | + 1,500 = 84,582.13 | 4,229.11 |
| May 2026 | + 1,500 = 86,082.13 | 4,304.11 |
| Jun 2026 | + 1,500 = 87,582.13 | 4,379.11 |
| Jul 2026 | + 1,500 = 89,082.13 | 4,454.11 |
| Aug 2026 | + 1,500 = 90,582.13 | 4,529.11 |
| Sep 2026 | + 1,500 = 92,082.13 | 4,604.11 |
| Oct 2026 | + 1,500 = 93,582.13 | 4,679.11 |
| Nov 2026 | + 1,500 = 95,082.13 | 4,754.11 |
| Dec 2026 | + 1,500 = 96,582.13 | 4,829.11 |

## Appendix B) TFSA staged sells (deterministic)

Monthly sell targets (CAD-equivalent):
- Feb: **$1,771.55**
- Mar: **$1,771.55**
- Apr: **$1,771.56**

Fixed sell order list (always the same order):
`QTUM → META → AI → MSFT → DIS → COIN → BRK.TO → VFV.TO → WEED.TO → AUSA.CN`

## Appendix C) Exceptions (buffer, rounding, late sells, distributions)

This appendix is the full deterministic “no judgment” rule set.

### C.1 If TFSA cash buffer would drop below 5%

Rule:
- Let `TargetCash` be the month-end value from Appendix A.
- If executing planned buys would make `EndingCash < TargetCash`:
  - Reduce that month’s buys by exactly `(TargetCash − EndingCash)` and leave it as cash.
  - Reduce buys starting from the **lowest priority** ETF (reverse of priority list): `VRE → VDY → ZRE → XIC → XEQT`.

### C.2 If distributions arrive mid-month

Rule:
- Distributions do not count toward the 5% buffer.
- Add them to **DRIP Sweep Cash** and reinvest on the next scheduled buy day (Section C.4).

### C.3 If sells lag or settle later than expected

Rule:
- Execute planned buys on schedule.
- Carry forward the remaining sell target and execute it on the next month’s first buy day.

### C.4 If sells complete early (or faster than expected)

Rule:
- Do not increase monthly buy totals.
- Excess cash remains as TFSA cash until the next scheduled tranche.

### C.5 If share rounding leaves leftover cash

Rule:
- Leftover cash carries forward to the next buy day.
- If it’s a Phase B month and you want to eliminate small leftovers: invest leftovers into **XEQT**, unless Appendix C.1 forces buffer repair.

## Appendix D) Drawdown override (mechanics)

### D.1 Trigger math (mechanical)

At month-end, compute drawdown for either index:
- S&P 500 (or proxy like `^GSPC`)
- TSX Composite (or proxy like `^GSPTSE`)

Definitions:
- `RecentHigh` = highest daily close over the prior 6 months
- `Current` = month-end daily close
- `Drawdown% = (Current − RecentHigh) / RecentHigh`

Trigger ON next month if either index is ≤ −15%.  
Trigger OFF next month when both are ≥ −10%.

### D.2 Cap enforcement (VDY + VRE ≤ 18% of TFSA)

Deterministic enforcement:
1. Compute `CurrentPct = (MV_VDY + MV_VRE) / MV_TFSA` at the prior month-end.
2. If `CurrentPct ≥ 18%`: set VDY/VRE buys to $0; redirect that slice into XEQT.
3. If `CurrentPct < 18%` but the planned buys would exceed 18%: buy only up to the cap; redirect overflow into XEQT.
