# Project Nova — Sprint 9 Delivery and Investment Review

**Sprint:** 27 April–10 May 2026 | **Cut-off:** 10 May 2026, 18:00 IST  
**Status:** R1/R2 live and stabilized; R3 Medium / Amber; investment watch triggered

> Synthetic case-study record. Execution, financial estimates, decisions and evidence are simulated.

## 1. Sprint execution

**Sprint Goal:** Enable verified notification preference management in a Done Increment and harden accessibility across released target journeys while maintaining R2 stabilization coverage.

| PBI | Selected SP | Completed SP | Evidence |
|---|---:|---:|---|
| NOVA-022 — Notification preferences | 5 | 5 | E-031: preference ownership, consent enforcement, failure handling and audit tests |
| NOVA-026 — Accessibility hardening | 5 | 5 | E-032: 24/24 accessibility regression scenarios; DEF-008 closed |
| **Total** | **10** | **10** | **Goal achieved** |

NOVA-022 and NOVA-026 meet applicable Done criteria; R3 customer exposure remains disabled pending release authorization. DEP-004 is verified for preference management; event-to-dispatch integration remains open under DEP-003. The 48 existing R1/R2 automated critical-journey regression scenarios passed (E-033). DEF-008 (keyboard focus not restored after closing contextual controls) was fixed and retested on 6 May. Zero open recorded test defects at cut-off.

Developers' planned availability: 65 person-days (80 nominal less 8 leave/holiday and 7 other unavailable). Actual availability for planned product work: 62 person-days (80 less 8 and 10 respectively; other unavailable includes additional R2 stabilization support). No story-point-to-person-day conversion is applied.

## 2. Cumulative delivery

| Measure | S8 close | S9 close |
|---|---:|---:|
| Sprints completed | 8 | 9 |
| Selected SP (selection events) | 96 | 106 |
| Unique completed SP | 91 | 101 |
| Returned SP | 5 | 5 |
| Selection completion | 94.8% | 95.3% |
| Sprint Goals achieved | 8/8 | 9/9 |
| Done PBIs | 18/29 | 20/29 |
| R3 completed / target SP | 0/38 | 10/38 |
| R3 remaining target SP | 38 | 28 |
| Post-horizon candidate SP | 16 | 16 |

R1 delivered 47 SP and R2 delivered 44 SP. The cumulative 101 unique completed SP include discovery and technical quality items; they do not represent 101 customer features.

## 3. Release 2 stabilization

Operations accepted ongoing R2 service support on 3 May after seven days of full eligible exposure (26 April 10:00–3 May 10:00 IST). Exit evidence includes 99.88% probe availability (10,080 observed minutes, 12 unavailable), p95 2.79 seconds, 0.75% error rate, no Sev-1/2 incidents, no unresolved return-write mismatch or duplicate authoritative record, and verified support ownership. MON-003 recovered during this window; no open incident at exit or at S9 cut-off. ACT-012 closed. Initiative-wide BAU handover remains separate (NOVA-028).

R2 outcome measurement remains pending: first comparable post-release cohort 27 April–24 May; seven-day assisted-contact attribution matures on 31 May. No premature product outcome claim is made.

## 4. Release 3 forecast

Nine completed Sprints have delivered 101 SP, mean 11.22 SP (range 10–13). Three remaining Sprints yield descriptive low / mean / high capacity of 30 / 33.67 / 39 SP. Remaining target is 28 SP, leaving 2 / 5.67 / 11 SP descriptive headroom; not a statistical confidence interval.

| Sprint | Target SP | Candidate scope |
|---|---:|---|
| S10: 11–24 May | 8 | NOVA-018 (5), NOVA-019 (3) |
| S11: 25 May–7 Jun | 10 | NOVA-023 (5), NOVA-025 (5) |
| S12: 8–21 Jun | 10 | NOVA-027 (5), NOVA-028 (5) |
| **Total** | **28** | **Six PBIs** |

DEC-007 target and existing 16 SP post-horizon deferrals remain unchanged. DEP-003 requires integrated event-to-dispatch verification (event identity/version, deduplication, consent recheck and retry/replay behavior). Specialist coverage is forecast for S10; no notifications are live. R3 remains Medium / Amber against 21 June pending integrated verification, outcome experiment, operational readiness and production authorization.

## 5. Investment review

Amounts in ₹ lakh; positive actual-minus-plan variance is adverse. Original plan and authorization unchanged.

| Cost category | S9 plan | S9 actual | Variance |
|---|---:|---:|---:|
| Core team | 8.30 | 8.30 | 0.00 |
| Platform/tooling | 0.70 | 0.75 | 0.05 |
| Specialist support | 0.40 | 0.50 | 0.10 |
| Release support | 0.00 | 0.65 | 0.65 |
| **Total** | **9.40** | **10.20** | **0.80** |

S9's previous forecast was ₹9.75 lakh (₹9.40 original plan + ₹0.35 stabilization estimate). Actual cost of ₹10.20 lakh replaces that estimate in full; the variance against the S8 forecast is ₹0.45 lakh. Additional stabilization coverage, enhanced probe/reconciliation support, and specialist validation explain the adverse cost.

| Measure | S8 close | S9 close |
|---|---:|---:|
| Planned expenditure to date | 77.70 | 87.10 |
| Actual expenditure to date | 80.11 | 90.31 |
| Adverse variance to original plan | 2.41 | 3.21 |
| Remaining forecast | 39.90 | 30.75 |
| Forecast at completion | 120.01 | 121.06 |
| Headroom to authorization | 4.99 | 3.94 |
| Margin to ₹121 watch threshold | 0.99 | -0.06 |

Remaining original plan: 9.30 + 9.20 + 11.40 = ₹29.90 lakh. S10 notification specialist estimate increases from ₹0.25 to ₹0.85 lakh (₹0.60 additional integrated replay, consent and delivery verification support). Remaining forecast = ₹30.75 lakh. Forecast revised by ₹1.05 lakh = ₹0.45 spent above prior S9 forecast + ₹0.60 additional future cost. Future estimate is not an incurred expense.

**Watch triggered:** ₹121.06 lakh is ₹0.06 lakh above the ₹121 lakh watch threshold and ₹3.94 lakh below the ₹125 lakh authorization. Forecast is ₹4.06 lakh above the original ₹117 lakh plan. Actual spend is 72.25% of authorization; forecast consumption is 96.85%. No funding breach or automatic request for more funding.

Under ACT-015, Delivery Lead and PO will review the remaining forecast with Finance at the Product & Investment Review on 12 May. Validate specialist quote and booking, review support consumption, avoid discretionary new scope, and review remaining options and implications with control owners. No saving is reflected until supported by evidence. Mandatory control and operational-readiness work cannot be cut to restore headroom. Escalate to Sponsor / Portfolio Governance if forecast exceeds authorization or a material horizon/product commitment change is required.

## 6. Actions and dependencies

| ID | Owner | Status / next action | Due |
|---|---|---|---|
| ACT-012 | Operations / QE | Closed; R2 stabilization exit accepted | 3 May |
| DEP-004 | Identity / Privacy / Engineering | Verified for preference capability; monitor on R3 integrated path | S10 |
| DEP-003 | Notification team / Engineering | Event contract verification still open; prove consent, deduplication and controlled replay before notification completion | 24 May |
| ACT-013 | Delivery Lead / Finance | S9 estimate consumed; validate revised S10 specialist estimate and reconcile actual cost | 24 May |
| ACT-015 | PO / Delivery Lead / Finance | Watch threshold reached; review cost options and next forecast at governance forum | 12 May |
| ACT-014 | Analytics / PO | R2 comparable outcome cohort and matured attribution; validate evidence | 31 May or later |
| DEC-007 | PO / Developers | 38 SP R3 target retained; assess readiness at each remaining Sprint | Each Sprint |

[Execution and forecast workbook](./Sprint-9-Execution-R2-Stabilization-and-R3-Forecast.xlsx) · [R2 stabilization exit](../04-Release-Management/R2-Stabilization-Exit.md) · [R3 preference and accessibility evidence](../02-Product-Planning/R3-Notification-Preferences-and-Accessibility.md) · [Previous delivery review](./Sprint-8-Delivery-and-Investment-Review.md)

Cumulative snapshot through S9; do not aggregate with prior snapshots.
