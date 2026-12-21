# Project Nova — Sprint 7 Delivery and Investment Review

**Sprint:** 30 March–12 April 2026 | **Cut-off:** 12 April 2026  
**Status:** R1 live / stabilized; R2 Medium confidence / Amber

> Synthetic case-study record. All costs, execution, test evidence and customer outcomes are simulated.

## 1. Sprint execution

**Sprint Goal:** Enable eligible digital return initiation with verified transaction integrity and safe failure handling.

| PBI | Selected SP | Completed SP | Evidence |
|---|---:|---:|---|
| NOVA-013 — Eligibility and available actions | 5 | 5 | E-023: source eligibility, permitted action and safe fallback |
| NOVA-014 — Digital return initiation | 8 | 8 | E-024: authorized write, idempotency, retry and reconciliation |
| **Total** | **13** | **13** | **Goal achieved** |

Returns / Engineering agreed ADR-002 on 30 March before selecting NOVA-014. CT-10–19 passed in integrated pre-production, including correction and retest of DEF-006 (confirmation focus after retry). DEP-002 is resolved for implementation; production verification is part of DEP-006. Planned Developers' availability 68 person-days (80 nominal less 6 leave/holidays and 6 other unavailable); actual 67 (80 less 6 and 7 respectively). No open recorded test defects at cut-off. R2 is not authorized or deployed.

## 2. Delivery position

| Metric | S1 | S2 | S3 | S4 | S5 | S6 | S7 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Planned Developer days | 70 | 69 | 68 | 65 | 70 | 69 | 68 |
| Actual Developer days | 68 | 67 | 67 | 64 | 67 | 66 | 67 |
| Selected SP (including additions) | 11 | 18 | 13 | 10 | 11 | 10 | 13 |
| Completed SP | 11 | 13 | 13 | 10 | 11 | 10 | 13 |
| Returned SP | 0 | 5 | 0 | 0 | 0 | 0 | 0 |
| Sprint Goal achieved | Yes | Yes | Yes | Yes | Yes | Yes | Yes |

81 unique completed SP / 86 selected SP across selection events = 94.2%; 7/7 goals achieved. Sixteen of 29 PBIs Done; 13 open, including four deferred candidates. Mean observed completion 11.57 SP; range 10–13 SP. Historical reselection remains in the denominator.

## 3. R2 scope and release forecast

| Scope reconciliation | SP |
|---|---:|
| Original R2 candidate estimate | 55 |
| Deferred under DEC-006 | 11 |
| Revised R2 scope | 44 |
| Completed through S6 (including discovery) | 21 |
| Completed in S7 | 13 |
| **Remaining** | **10** |

Remaining PBIs: NOVA-015 (tracking, 5 SP) and NOVA-021 (automated critical-journey regression, 5 SP). One Sprint to 26 April.

| Descriptive S8 forecast | SP | Gap: remaining less forecast |
|---|---:|---:|
| Low (observed minimum) | 10.00 | 0.00 |
| Mean (seven observations) | 11.57 | −1.57 |
| High (observed maximum) | 13.00 | −3.00 |

Capacity outlook improves; Medium / Amber retained because the low scenario allows no margin, integrated regression and release controls remain pending, and production authorization has not been issued. No statistical probability inferred. S8 prioritizes both remaining PBIs and readiness verification; defer rollout if mandatory controls are not met.

## 4. Investment review

Amounts in ₹ lakh. Variance = actual minus original plan; positive is adverse.

| Cost category | S7 plan | S7 actual | Variance |
|---|---:|---:|---:|
| Core team | 8.30 | 8.30 | 0.00 |
| Platform/tooling | 0.70 | 0.72 | 0.02 |
| Specialist support | 0.40 | 0.70 | 0.30 |
| Release support | 0.00 | 0.00 | 0.00 |
| **Total** | **9.40** | **9.72** | **0.32** |

| Measure | S6 close | S7 close |
|---|---:|---:|
| Planned expenditure to date | 57.70 | 67.10 |
| Actual expenditure to date | 59.36 | 69.08 |
| Adverse variance | 1.66 | 1.98 |
| Remaining forecast | 59.60 | 49.90 |
| Forecast total | 118.96 | 118.98 |
| Forecast headroom | 6.04 | 6.02 |

ACT-011 closed. The S6 forecast for S7 included an incremental ₹0.30 L specialist estimate (S7 forecast ₹9.70 L). Actual S7 cost of ₹9.72 L replaces that estimate; forecast increases by ₹0.02 L only. Remaining S8–S12 original plan ₹49.90 L; no additional forecast adjustment identified at cut-off. Forecast below ₹121 L watch threshold and ₹125 L authorized guardrail. No change to original plan or funding authorization.

## 5. R1 product outcome assessment

ACT-008 closed following the 05 April contact-attribution maturity and 07 April validation. The 28-day comparable R1 cohort shows self-service completion 65.20% to 71.36%, contact rate 18.00% to 15.00%, abandonment 21.40% to 16.85%, and CSAT 3.71 to 4.00/5. Results cover R1 eligible order journeys only; they do not establish causality, overall target achievement, or R2 performance.

## 6. Next actions

| ID | Owner | Action | Due |
|---|---|---|---|
| DEP-006 | Engineering / QE / Operations | Complete R2 regression, guardrail and production-readiness verification; obtain rollout decision | S8 |
| DEP-003 | Notification team | Confirm event contract and consent rules before deferred candidates are selected | S8 review |
| DEC-006 follow-up | PO / Developers | Reassess R3 candidate capacity and notification outcome exposure | S8 review |
| Outcome monitoring | Analytics / PO | Validate subsequent full cohort; monitor exception guidance and assisted-contact trend | Next monthly review |

[Execution, forecast and cohort workbook](./Sprint-7-Execution-R2-Forecast-and-R1-Outcomes.xlsx) · [Transaction integrity](../02-Product-Planning/R2-Return-Initiation-Transaction-Integrity.md) · [R1 outcome assessment](../04-Release-Management/R1-Product-Outcome-Assessment.md) · [Previous Sprint 6 review](./Sprint-6-Delivery-and-Investment-Review.md)

Cumulative snapshot through S7; do not aggregate with prior snapshots.
