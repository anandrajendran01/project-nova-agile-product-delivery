# Project Nova — Sprint 5 Delivery and Investment Review

**Sprint:** 02–15 March 2026  
**Reporting cut-off:** 15 March 2026  
**Status:** R1 live / stabilized; R2 Low confidence / At risk

> Synthetic case-study record. All execution, customer feedback, expenditure, technical evidence and decisions are simulated.

## 1. Sprint execution

**Sprint Goal:** Resolve R2 journey and interface uncertainty; establish notification constraints.

| PBI | Selected SP | Completed SP | Evidence |
|---|---:|---:|---|
| NOVA-011 — Return/refund journey discovery | 3 | 3 | E-018: 03 March workshop; journey and failure-point map |
| NOVA-017 — Notification event and consent spike | 3 | 3 | E-019: consent and order-event rules reviewed; refund trigger unconfirmed |
| NOVA-012 — Return/refund API validation | 5 | 5 | E-020: sandbox contract and representative payloads assessed |
| **Total** | **11** | **11** | **Goal achieved** |

NOVA-011 and NOVA-017 were selected at planning after confirming discovery prerequisites. NOVA-012 was held until representative sandbox payloads arrived on 05 March. Developers added the item in consultation with the Product Owner, within available capacity and without changing the Sprint Goal. Initial selection: 6 SP; added during Sprint: 5 SP. All discovery objectives were met; completion does not indicate production implementation or dependency closure.

Planned Developers' availability: 70 person-days (80 nominal less 5 leave/holidays and 5 other unavailable). Actual: 67 (80 less 6 leave/holidays and 7 other unavailable, including stabilization coverage). No new recorded test defects or open test defects at cut-off.

## 2. Delivery position

| Measure | S1 | S2 | S3 | S4 | S5 |
|---|---:|---:|---:|---:|---:|
| Planned Developer person-days | 70 | 69 | 68 | 65 | 70 |
| Actual Developer person-days | 68 | 67 | 67 | 64 | 67 |
| Selected SP (incl. in-Sprint additions) | 11 | 18 | 13 | 10 | 11 |
| Completed SP | 11 | 13 | 13 | 10 | 11 |
| Returned SP | 0 | 5 | 0 | 0 | 0 |
| Goal achieved | Yes | Yes | Yes | Yes | Yes |

Cumulative selection events: 63 SP; unique completed SP: 58; selection completion: 92.1%. Mean completed SP: 11.6; observed range: 10–13. Five of five goals achieved. Twelve of 28 original PBIs Done; one additional PBI (NOVA-029) created; 17 of 29 total PBIs remain open, including deferred NOVA-009. No partial credit for historical returned work. S5 completion includes discovery only, not R2 production features.

## 3. Release and product position

R1 reached full eligible exposure on 01 March. Operations approved R1-STAB-EXIT on 08 March after seven-day full-exposure monitoring and support acceptance. See [R1 stabilization exit](../04-Release-Management/R1-Stabilization-Exit.md). Final initiative BAU handover remains open.

Early feedback review and discovery support reprioritizing NOVA-016 and adding NOVA-029 under DEC-005. See [R2 discovery and prioritization decision](../02-Product-Planning/R2-Discovery-and-Prioritization-Decision.md).

The 02–29 March full-exposure outcome cohort is still open. Assisted-contact attribution matures on 05 April. All comparable product outcome actuals remain pending; qualitative feedback is not a validated KPI.

## 4. R2 forecast

| Measure | SP |
|---|---:|
| Previously estimated discovery (NOVA-011/012) | 8 |
| Newly estimated original R2 candidates (NOVA-013–021) | 42 |
| New technical enabler NOVA-029 | 5 |
| Total current R2 candidate estimate | 55 |
| Completed discovery (NOVA-011/012/017) | 11 |
| Remaining candidate work | 44 |

Three Sprints remain to the 26 April R2 forecast anchor. Based on five observed Sprints, descriptive delivery scenarios are 30 / 34.8 / 39 SP (low / mean-based / high). Shortfall: 14 / 9.2 / 5 SP respectively. Work mix and dependency constraints may reduce achievable delivery. These scenarios are not statistical confidence estimates.

R2 confidence is Low / At risk. DEC-005 changes ordering, not release authorization or committed scope. ACT-009: Product Owner and Developers to evaluate scope alternatives in S6 planning. No optional PBI deferral approved at this cut-off. Mandatory quality and safety controls must remain. R3 anchor 21 June unchanged.

## 5. Investment review

All amounts in ₹ lakh.

| Cost category | S5 plan | S5 actual | Actual − plan |
|---|---:|---:|---:|
| Core team | 8.30 | 8.30 | 0.00 |
| Platform/tooling | 0.70 | 0.74 | 0.04 |
| Specialist support | 0.50 | 0.60 | 0.10 |
| Release/stabilization | 0.00 | 0.15 | 0.15 |
| **Total** | **9.50** | **9.79** | **0.29** |

| Measure | S4 close | S5 close |
|---|---:|---:|
| Planned expenditure to date | 38.70 | 48.20 |
| Actual expenditure to date | 39.35 | 49.14 |
| Adverse variance | 0.65 | 0.94 |
| Remaining forecast | 78.30 | 69.40 |
| Forecast total | 117.65 | 118.54 |
| Forecast headroom | 7.35 | 6.46 |

Remaining forecast = original S6–S12 plan ₹68.80 L + ₹0.60 L estimated specialist support for S6 API contract validation (ACT-010). The incremental cost is a forecast, not actual or funding approval. Total forecast remains below ₹121 L watch threshold and ₹125 L authorization. No change to original cost plan or initiative end date.

## 6. Next review actions

| ID | Owner | Action | Review |
|---|---|---|---|
| DEP-002 | Returns team / Engineering | Confirm production contract, safe status mapping and write/idempotency rules | S6 |
| DEP-003 | Notification team / Engineering | Confirm refund trigger and eligible consent/event contract | S6 |
| ACT-009 | PO / Developers | Evaluate R2 scope and sequence alternatives; protect core return/refund value and controls | S6 planning |
| ACT-010 | Delivery Lead / Finance | Validate ₹0.60 L specialist estimate | S6 |
| ACT-008 | Analytics / PO | Validate cohort comparability and attribution maturity | 05 April |

## Supporting records

- [Sprint 5 execution workbook](./Sprint-5-Execution-and-R2-Forecast.xlsx)
- [Sprint 4 delivery review](./Sprint-4-Delivery-and-Investment-Review.md)
- [R1 stabilization exit](../04-Release-Management/R1-Stabilization-Exit.md)
- [R2 discovery and prioritization decision](../02-Product-Planning/R2-Discovery-and-Prioritization-Decision.md)

Cumulative snapshot through S5; do not aggregate with prior snapshots.
