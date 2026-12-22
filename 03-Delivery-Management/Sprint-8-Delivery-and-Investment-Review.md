# Project Nova — Sprint 8 Delivery and Investment Review

**Sprint:** 13–26 April 2026 | **Cut-off:** 26 April 2026, 18:00 IST  
**Status:** R1 live and stabilized; R2 live / stabilization open; R3 Medium / Amber

> Synthetic case-study record. Execution, costs, evidence and governance decisions are simulated.

## 1. Sprint execution

**Sprint Goal:** Complete return progress visibility and critical-journey regression coverage, enabling a release-ready R2 Increment.

| PBI | Selected SP | Completed SP | Evidence |
|---|---:|---:|---|
| NOVA-015 — Return progress and next step | 5 | 5 | E-025: source status mapping, next action and safe unavailable state |
| NOVA-021 — R1/R2 automated critical-journey regression | 5 | 5 | E-026: 48/48 regression scenarios passed |
| **Total** | **10** | **10** | **Goal achieved** |

The integrated Increment meets applicable Done criteria. DEF-007 (internal label exposed for unknown tracking state) fixed and retested on 21 April; zero open recorded test defects. Planned Developers' availability 66 person-days (80 nominal less 7 leave/holidays and 7 other unavailable); actual 64 (80 less 8 and 8 respectively).

## 2. Cumulative delivery position

| Metric | S1 | S2 | S3 | S4 | S5 | S6 | S7 | S8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Planned Developer days | 70 | 69 | 68 | 65 | 70 | 69 | 68 | 66 |
| Actual Developer days | 68 | 67 | 67 | 64 | 67 | 66 | 67 | 64 |
| Selected SP (incl. additions) | 11 | 18 | 13 | 10 | 11 | 10 | 13 | 10 |
| Completed SP | 11 | 13 | 13 | 10 | 11 | 10 | 13 | 10 |
| Returned SP | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 |
| Sprint Goal achieved | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |

91 unique completed SP / 96 selected SP across selection events = 94.8%; 8/8 Sprint Goals achieved. Eighteen of 29 PBIs Done; 11 open. Mean observed completion 11.375 SP, range 10–13 SP. R1 47 SP; revised R2 44 SP completed (34 prior + 10 S8). No remaining revised R2 scope. Discovery and technical quality items are included; not all SP represent production-facing functionality.

## 3. Release 2 decision and status

R2-GO issued by Enterprise Release / Change Governance on 24 April following seven mandatory gate checks. Staged exposure reached 100% of the eligible R2 population on 26 April at 10:00 IST, meeting the original release anchor. Initial 48-hour mixed-exposure probe availability 99.90%, with only eight hours at full exposure. No open rollout incident or Sev-1/2 incident at cut-off. Stabilization remains open until Operations acceptance after seven full-exposure days. The new R2 outcome cohort has not matured.

## 4. Release 3 outlook

DEC-007 evaluated 54 SP of open candidate work: 38 initially planned R3 SP plus 16 earlier deferred SP. Product Owner approves a target of 38 SP (8 PBIs), retaining 16 SP (3 PBIs) for post-horizon ordering. Descriptive low / mean / high throughput forecasts for S9–S12 are 40 / 45.5 / 52 SP. R3 remains Medium / Amber because the low forecast leaves two points of headroom and stabilization, preference/notification integration, experiment and release readiness are pending. No new funding or horizon authorization; no Sprint-level commitment.

## 5. Investment review

Amounts in ₹ lakh. Variance = actual minus original plan; positive is adverse.

| Cost category | S8 plan | S8 actual | Variance |
|---|---:|---:|---:|
| Core team | 8.30 | 8.30 | 0.00 |
| Platform/tooling | 0.70 | 0.73 | 0.03 |
| Specialist support | 0.40 | 0.55 | 0.15 |
| Release support | 1.20 | 1.45 | 0.25 |
| **Total** | **10.60** | **11.03** | **0.43** |

| Measure | S7 close | S8 close |
|---|---:|---:|
| Planned expenditure to date | 67.10 | 77.70 |
| Actual expenditure to date | 69.08 | 80.11 |
| Adverse variance | 1.98 | 2.41 |
| Remaining forecast | 49.90 | 39.90 |
| Forecast total | 118.98 | 120.01 |
| Forecast headroom | 6.02 | 4.99 |

Original S9–S12 plan ₹39.30 lakh. ACT-013 adds estimated ₹0.35 lakh additional S9 stabilization coverage and ₹0.25 lakh S10 notification specialist validation. Remaining forecast = ₹39.90 lakh; forecast total increases by ₹1.03 lakh (₹0.43 S8 adverse variance + ₹0.60 future estimates). These future estimates are not actuals; replace with actual cost when incurred. Forecast is ₹0.99 lakh below the ₹121 lakh watch threshold and ₹4.99 lakh below the ₹125 lakh authorized envelope. Original ₹117 lakh plan retained.

## 6. Next actions

| ID | Owner | Action | Due |
|---|---|---|---|
| ACT-012 | Operations / QE | Review R2 stabilization and write reconciliation; accept support or extend | 03 May |
| DEP-004 | Identity / Privacy / Engineering | Confirm preference API ownership and consent in integration | S9 |
| DEP-003 | Notification team / Engineering | Verify event contract, consent and deduplication before implementation completion | S10 |
| ACT-013 | Delivery Lead / Finance | Reconcile additional stabilization and specialist estimates | S9–S10 close |
| ACT-014 | Analytics / Product Owner | Validate R2 full-exposure cohort and matured attribution | 31 May or later |
| DEC-007 follow-up | PO / Developers | Reassess throughput, candidate scope and release readiness | Each remaining Sprint |

[Execution workbook](./Sprint-8-Execution-R2-Release-and-R3-Forecast.xlsx) · [R2 release readiness and rollout](../04-Release-Management/R2-Release-Readiness-and-Rollout.md) · [R3 scope decision](../02-Product-Planning/R3-Scope-Prioritization-and-Forecast.md) · [Previous Sprint 7 review](./Sprint-7-Delivery-and-Investment-Review.md)

Cumulative snapshot through S8; do not aggregate with prior snapshots.

