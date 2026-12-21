# Project Nova — Sprint 6 Delivery and Investment Review

**Sprint:** 16–29 March 2026 | **Cut-off:** 29 March 2026  
**Status:** R1 live / stabilized; R2 Medium confidence / Amber

> Synthetic case-study record. All execution, technical evidence, costs and decisions are simulated.

## 1. Sprint execution

**Sprint Goal:** Provide verified refund-stage visibility with safe handling of unavailable or unreliable source information.

| PBI | Selected SP | Completed SP | Evidence |
|---|---:|---:|---|
| NOVA-029 — Refund status adapter | 5 | 5 | E-021: read contract, normalization, authorization and fallback tests |
| NOVA-016 — Refund stage, timing and exceptions | 5 | 5 | E-022: integrated refund UI; supported status and timestamp; no unreliable ETA |
| **Total** | **10** | **10** | **Goal achieved** |

Sprint planning confirmed the read contract prerequisites for the adapter; implementation followed ADR-001 approval on 17 March. NOVA-016 was sequenced after the adapter. DEF-005 (inaccessible unknown-state fallback label) was fixed and retested before completion. Integrated Increment meets applicable Done criteria in pre-production; R2 has not been authorized or deployed. Planned Developers’ availability 69 person-days (80 nominal less 5 leave/holidays and 6 other unavailable); actual 66 (80 less 6 and 8 respectively). No open recorded test defects at close.

## 2. Delivery position

| Metric | S1 | S2 | S3 | S4 | S5 | S6 |
|---|---:|---:|---:|---:|---:|---:|
| Planned Developer days | 70 | 69 | 68 | 65 | 70 | 69 |
| Actual Developer days | 68 | 67 | 67 | 64 | 67 | 66 |
| Selected SP (including additions) | 11 | 18 | 13 | 10 | 11 | 10 |
| Completed SP | 11 | 13 | 13 | 10 | 11 | 10 |
| Returned SP | 0 | 5 | 0 | 0 | 0 | 0 |
| Sprint Goal achieved | Yes | Yes | Yes | Yes | Yes | Yes |

68 unique completed SP / 73 selected SP across events = 93.2% selection completion; 6/6 goals achieved. Fourteen of 29 PBIs Done; 15 open, including four deferred candidates. Mean 11.33 SP; range 10–13 SP. Historical reselection is included in the denominator.

## 3. R2 scope decision and forecast

DEC-006 (16 March): Product Owner approved deferral of NOVA-018/019/020 (11 SP) to post-R2 candidates. Retain core returns/refund resolution, safe fallback and mandatory controls. Notification engagement target remains unchanged but delivery opportunity shifts later; R3 capacity impact must be reviewed. See [ADR-001 and scope decision](../02-Product-Planning/R2-Architecture-and-Scope-Decision.md).

| Scope reconciliation | SP |
|---|---:|
| S5 R2 candidate estimate | 55 |
| Deferred | 11 |
| Revised R2 scope | 44 |
| Completed discovery | 11 |
| Completed S6 implementation | 10 |
| Remaining | 23 |

Remaining: NOVA-013 (5), NOVA-014 (8), NOVA-015 (5), NOVA-021 (5). Two Sprints to 26 April. Low / mean / high descriptive forecasts: 20 / 22.67 / 26 SP; gap: 3 / 0.33 / −3 SP. Medium / Amber: mean case remains marginally short, write contract and release controls unresolved. No statistical probability inferred. S7 planning to confirm readiness; proposed sequencing eligibility and initiation before tracking, with regression work throughout. Do not select initiation until write authorization and idempotency rules are agreed. R2 production authorization remains pending.

## 4. Investment review

Amounts in ₹ lakh.

| Cost category | S6 plan | S6 actual | Actual − plan |
|---|---:|---:|---:|
| Core team | 8.30 | 8.30 | 0.00 |
| Platform/tooling | 0.70 | 0.72 | 0.02 |
| Specialist support | 0.50 | 1.20 | 0.70 |
| Release support | 0.00 | 0.00 | 0.00 |
| **Total** | **9.50** | **10.22** | **0.72** |

| Measure | S5 close | S6 close |
|---|---:|---:|
| Planned expenditure to date | 48.20 | 57.70 |
| Actual expenditure to date | 49.14 | 59.36 |
| Adverse variance | 0.94 | 1.66 |
| Remaining forecast | 69.40 | 59.60 |
| Forecast total | 118.54 | 118.96 |
| Forecast headroom | 6.46 | 6.04 |

S6 specialist actual replaces the previous ₹0.60 L incremental forecast; it is not carried forward again. Remaining original S7–S12 plan ₹59.30 L plus ₹0.30 L estimated S7 specialist validation (ACT-011). Forecast remains below ₹121 L watch threshold and ₹125 L authorization. No funding or horizon change.

## 5. Product measurement and next actions

R1 full-exposure cohort (02–29 March) closes at this cut-off. Analytics must reconcile eligible population, event deduplication and completion/abandonment windows; assisted-contact attribution matures 05 April. Comparable actuals remain pending. No R2 production outcome is available.

| ID | Owner | Action | Due |
|---|---|---|---|
| DEP-002 | Returns / Engineering | Confirm write authorization, idempotency and error semantics before initiation selection | S7 planning / review |
| DEP-003 | Notification team | Confirm refund event contract for future candidates | S7 review |
| ACT-011 | Delivery Lead / Finance | Validate S7 specialist estimate | S7 close |
| ACT-008 | Analytics / PO | Validate R1 comparable outcome cohort and attribution | 05 April |
| DEC-006 follow-up | PO / Developers | Reassess R3 candidate capacity and notification outcome exposure | S8 review |

[Execution and forecast workbook](./Sprint-6-Execution-and-R2-Recovery-Forecast.xlsx) · [Previous delivery review](./Sprint-5-Delivery-and-Investment-Review.md)

Cumulative snapshot through S6; do not aggregate with prior snapshots.
