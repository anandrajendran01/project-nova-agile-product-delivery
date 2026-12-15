# Project Nova — Sprint 4 Delivery and Investment Review

**Reporting cut-off:** 01 March 2026, 18:00 IST (synthetic project calendar)  
**Delivery position:** R1 revised scope complete; production live; stabilization open  
**Investment position:** Within authorization; cumulative adverse variance ₹0.65 L  
**R2:** Medium / watch — DEP-002 discovery readiness remains at risk

> All execution, testing, release decisions, production monitoring and expenditure records are simulated. Evidence IDs reference scenario records in the accompanying workbook, not real system exports.

## 1. Sprint 4 execution — 16 February–01 March 2026

**Sprint Goal:** Establish operational readiness and validate performance for R1.

| PBI | Selected SP | Completed SP | Evidence | Result |
|---|---:|---:|---|---|
| NOVA-008 — Journey logging and operational alerts | 5 | 5 | E-012 | Done |
| NOVA-010 — Performance testing | 5 | 5 | E-013 | Done |
| **Total** | **10** | **10** | | **Goal achieved** |

Developers' planned availability: 65 person-days (80 nominal less 11 leave/holiday and 4 other unavailable days). Actual availability: 64 person-days (12 leave/holiday and 4 other unavailable days).

- E-012: Correlated logs, privacy-safe payloads, failure alert delivery to the named support queue and runbook linkage verified. DEF-004 (missing correlation ID in a test alert) corrected and retested.
- E-013: Representative pre-production workload sustained 200 concurrent users for 60 minutes; 24,000 requests, 144 errors (0.60%); p95 end-to-end response time 2.64 seconds. Agreed thresholds passed.
- ACT-004 joint operational/performance rehearsal and mandatory mobile/accessibility checks completed. ACT-005 release readiness action closed after authorization.

## 2. Cumulative delivery

| Measure | S1 | S2 | S3 | S4 |
|---|---:|---:|---:|---:|
| Planned Developers' person-days | 70 | 69 | 68 | 65 |
| Actual Developers' person-days | 68 | 67 | 67 | 64 |
| Selected SP | 11 | 18 | 13 | 10 |
| Completed SP | 11 | 13 | 13 | 10 |
| Returned SP | 0 | 5 | 0 | 0 |
| Completion rate | 100% | 72.2% | 100% | 100% |
| Sprint Goal | Achieved | Achieved | Achieved | Achieved |
| New test defects | 0 | 2 | 1 | 1 |
| Test defects closed | 0 | 1 | 2 | 1 |
| Open test defects | 0 | 1 | 0 | 0 |

Cumulative selection events: 52 SP, including the five points returned in S2 and reselected in S3. Unique completed work: 47 SP; selection completion 90.4%; mean completed SP 11.75. Nine of 28 original PBIs completed; 19 remain open. Four of four Sprint Goals achieved. The historical return is no longer open work.

## 3. R1 scope reconciliation and release position

| Scope | SP |
|---|---:|
| Original R1 candidate scope | 52 |
| Deferred NOVA-009 (ACT-003) | 5 |
| Revised R1 candidate scope | 47 |
| Completed | 47 |
| Remaining revised scope | 0 |

NOVA-009 remains a post-R1 candidate. Mandatory supported mobile/accessibility requirements passed E-014 and were not deferred. No estimate changes or new PBIs. Completed scope includes discovery, measurement and quality work; it is not a count of production features.

R1-GO authorized on 27 February; full eligible exposure achieved 01 March, meeting the forecast anchor. Stabilization exit remains pending on 08 March. See [R1 release readiness and rollout record](../04-Release-Management/R1-Release-Readiness-and-Rollout.md) for authorization, controls, rollout and monitoring.

## 4. Investment review

All amounts in ₹ lakh.

| Cost component | S4 plan | S4 actual | Actual − plan |
|---|---:|---:|---:|
| Core team | 8.30 | 8.30 | 0.00 |
| Platform/tooling | 0.70 | 0.73 | 0.03 |
| Specialist support | 0.60 | 0.65 | 0.05 |
| Release/stabilization | 0.80 | 0.90 | 0.10 |
| **Total** | **10.40** | **10.58** | **0.18** |

| Cumulative investment position | S3 close | S4 close |
|---|---:|---:|
| Planned expenditure | 28.30 | 38.70 |
| Actual expenditure | 28.77 | 39.35 |
| Adverse variance | 0.47 | 0.65 |
| Remaining forecast | 88.70 | 78.30 |
| Forecast total | 117.47 | 117.65 |
| Forecast headroom | 7.53 | 7.35 |

Authorization ₹125.00 L; initial plan ₹117.00 L; watch threshold ₹121.00 L. Current forecast assumes S5–S12 cost plan unchanged, including ongoing support within the envelope. Additional specialist or stabilization costs, if required, must be reflected in the next forecast. No funding or horizon extension.

## 5. S5 readiness and R2 forecast

DEP-002 remains At risk: Returns team workshop confirmed for 03 March; representative sandbox payloads due 05 March. NOVA-011 (3 SP) and NOVA-012 (5 SP) remain refined, not automatically selected. Confirm NOVA-011 readiness at planning and hold NOVA-012 until required dependency evidence exists. Discovery remains 8 SP; detailed R2 feature estimate pending. R2 anchor 26 April remains provisional (Medium / watch). R3 anchor 21 June unchanged.

ACT-007: Validate dependency samples and reserve discovery capacity before committing to downstream R2 feature work; Product Owner and Developers to review in S5. ACT-006: Operations to review R1 stabilization exit on 08 March.

## 6. Product outcome position

The full-exposure cohort is planned for 02–29 March. Seven-day contact attribution matures on 05 April; abandonment uses the agreed 24-hour window. Outcome analysis must distinguish R1-exposed journeys from the broader targeted population and use comparable pre-release populations. R1-specific early signals may support subsequent prioritization but must not be represented as achieved six-month KPIs. All actual outcome cells remain blank at this cut-off.

## Supporting records

- [Sprint 4 execution and R1 forecast workbook](./Sprint-4-Execution-and-R1-Forecast.xlsx)
- [Sprint 3 delivery review](./Sprint-3-Delivery-Recovery-and-Investment-Review.md)
- [R1 release readiness and rollout](../04-Release-Management/R1-Release-Readiness-and-Rollout.md)
- [Product outcome framework](../00-Project-Overview/Product-Brief-and-Outcome-Framework.md)

This is a cumulative snapshot through Sprint 4; do not aggregate it with prior snapshots.
