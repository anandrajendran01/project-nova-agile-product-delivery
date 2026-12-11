# Project Nova — Sprint 3 Delivery Recovery and Investment Review

**Reporting cut-off:** 15 February 2026 (synthetic project calendar)  
**Delivery position:** Amber — R1 conditional recovery  
**Investment position:** Within authorization; adverse variance ₹0.47 L  
**Production releases:** None

> All delivery records, decisions, test evidence and expenditure actuals are simulated. Evidence IDs refer to scenario records in the accompanying workbook, not actual test-system exports.

## 1. Release scope decision — ACT-003

**Decision date:** 02 February 2026 (S3 planning)  
**Decision owner:** Product Owner  
**Consulted:** Developers, UX, Quality Engineer, Delivery Lead, Operations and relevant control owners

| Option assessed at S3 planning | Remaining R1 scope | Assessment |
|---|---:|---|
| Retain original R1 candidate scope | 28 SP | 2–6 SP shortfall against S3–S4 scenario of 22–26 SP |
| Defer optional mobile enhancement NOVA-009 | 23 SP | Fits base scenario of 24 SP; low case remains 1 SP short |
| Defer production release if mandatory criteria fail | Subject to readiness | Preserves mandatory controls; timing decision through release governance |

**Decision:** Defer NOVA-009 (5 SP) to the post-R1 candidate backlog. Existing supported mobile order timeline and next-action behavior passed a targeted smoke assessment (E-009); optional layout improvements are separable. Full relevant mobile and accessibility checks remain mandatory at R1 readiness. If those checks fail, remediate or defer the affected release rather than waive the controls.

Retain NOVA-005, NOVA-007, NOVA-008 and NOVA-010 in R1. Move NOVA-011 and NOVA-012 (8 SP combined) to the S5 forecast for R2 discovery. Reassess R2 scope, capacity and dependency readiness following S4.

Original R1 estimate remains 52 SP for comparison. Current candidate scope is 47 SP. No PBI estimate has changed and no work is cancelled. The S4 release anchor, six-month delivery horizon and ₹125.00 L authorization remain unchanged. The decision is within Product Owner authority; production authorization is separate.

## 2. Sprint 3 execution — 02–15 February 2026

**Sprint Goal:** Provide actionable order exceptions and validate reliable R1 measurement.

| PBI | Selected SP | Completed SP | Evidence | Result |
|---|---:|---:|---|---|
| NOVA-007 — R1 outcome monitoring dashboard | 5 | 5 | E-007 | Done |
| NOVA-005 — Actionable exception/delay messaging | 8 | 8 | E-008 | Done |
| **Total** | **13** | **13** | | **Goal achieved** |

- E-007: Deduplicate eligible events by journey ID, reconcile controlled test totals and execute duplicate-event regression scenarios; telemetry access and privacy checks completed for the item. DEF-002 and improvement action ACT-002 closed.
- E-008: Supported delay/exception codes mapped to approved customer messages; unknown-code fallback, authorized access and required telemetry tested. DEF-003 (inaccurate fallback guidance) corrected and retested before completion.
- Both items integrated and demonstrated in the test-environment Increment. No production rollout occurred.

The five points returned in S2 were selected again in S3 and counted as completed only once. No additional five-point defect item has been created.

## 3. Delivery and quality position

| Measure | S1 | S2 | S3 |
|---|---:|---:|---:|
| Planned available Developers' person-days | 70 | 69 | 68 |
| Actual available Developers' person-days | 68 | 67 | 67 |
| Selected SP | 11 | 18 | 13 |
| Completed SP | 11 | 13 | 13 |
| Returned SP | 0 | 5 | 0 |
| Completion rate | 100% | 72.2% | 100% |
| Sprint Goal | Achieved | Achieved | Achieved |
| New test defects | 0 | 2 | 1 |
| Test defects closed | 0 | 1 | 2 |
| Open test defects at close | 0 | 1 | 0 |
| Planned cost (₹ L) | 9.50 | 9.40 | 9.40 |
| Actual cost (₹ L) | 9.55 | 9.65 | 9.57 |

Cumulative selected SP across Sprint selection events: 42; unique completed SP: 37; completion rate across selection events: 88.1%. The five-point S2 return is historical and has since been completed. Three of three Sprint Goals achieved.

Seven of the original 28 PBIs have completed; 21 remain open, including NOVA-009. No new PBIs or estimate changes have been introduced. Refer to the workbook for the current backlog snapshot.

**ACT-004 (S3 retrospective):** Developers and QE to conduct a joint operational/performance test rehearsal and verify mandatory mobile/accessibility checks before the R1 release recommendation. Review evidence in S4.

## 4. R1 forecast at S3 close

| Measure | SP |
|---|---:|
| Original R1 candidate scope | 52 |
| Approved deferral (NOVA-009) | 5 |
| Current R1 candidate scope | 47 |
| Completed original R1 work | 37 |
| Remaining original scope | 15 |
| **Remaining current R1 scope** | **10** |
| R2 discovery deferred to S5 forecast | 8 |

Observed completed points in S1–S3: 11, 13, 13. The one-Sprint descriptive S4 scenario is 11–13 SP (mean 12.33). This is not a statistical prediction. Available Developers' capacity for S4 is forecast at 65 person-days; lower than S3 actual of 67. Work mix and readiness also differ.

| S4 scenario | Low | Base | High |
|---|---:|---:|---:|
| Descriptive forecast delivery (SP) | 11 | 12.33 | 13 |
| Gap against current 10 SP | -1 | -2.33 | -3 |
| Gap against original remaining 15 SP | 4 | 2.67 | 2 |

Positive gap means additional delivery needed; negative gap is a nominal scenario surplus, not a commitment to add work.

**R1 confidence:** Medium / Amber, improved from Low / At Risk. The remaining candidate scope fits the descriptive scenario range after the scope decision, but quality, dependency and release authorization remain pending. No change to forecast anchor of 01 March 2026.

R2 confidence: Medium / watch, pending discovery and updated capacity. R3 confidence: Low to Medium.

## 5. Sprint 4 readiness and dependencies

| PBI / dependency | Position at S3 close | Next action |
|---|---|---|
| NOVA-008 (5 SP) | Ready for S4 consideration; E-010 | Verify correlated logs, privacy-safe payloads, alert delivery to support queue and runbook linkage |
| NOVA-010 (5 SP) | Ready for S4 consideration; E-011 | Execute performance tests: synthetic scenario threshold p95 end-to-end order status response ≤3s at 200 concurrent users, error rate ≤1% |
| DEP-001 | On track | Verify order exception integration in release candidate |
| DEP-005 | On track | Verify production telemetry coverage; dashboard test evidence is complete |
| DEP-006 | Open | Provisional S4 release slot acknowledged; confirm operational support and production authorization |
| DEP-002 | At risk | Confirm returns/refund discovery availability for S5 and reassess R2 forecast |

The NOVA-010 workload and thresholds are synthetic acceptance criteria for this release candidate, not a measured production SLO. Both S4 PBIs remain candidates for selection by Developers during Sprint Planning.

**ACT-005 — release action:** Confirm mandatory mobile/accessibility requirements, security/privacy, performance, telemetry coverage, operational support and enterprise production authorization. No mandatory release requirement has been removed by ACT-003.

## 6. Investment review

All amounts in ₹ lakh.

| Cost category | Planned S3 | Actual S3 | Actual − plan |
|---|---:|---:|---:|
| Core team | 8.30 | 8.30 | 0.00 |
| Platform/tooling | 0.70 | 0.72 | 0.02 |
| Specialist support | 0.40 | 0.55 | 0.15 |
| Release support | 0.00 | 0.00 | 0.00 |
| **Total** | **9.40** | **9.57** | **0.17** |

Specialist effort includes targeted analytics/quality validation within the existing expenditure authorization. No incremental funding or schedule extension assumed.

| Investment position | ₹ L |
|---|---:|
| Authorized investment | 125.00 |
| Original planned consumption | 117.00 |
| Planned through S3 | 28.30 |
| Actual through S3 | 28.77 |
| Adverse variance | 0.47 |
| Remaining forecast (S4–S12) | 88.70 |
| **Forecast total cost** | **117.47** |
| **Forecast headroom** | **7.53** |
| Early-warning threshold | 121.00 |

Remaining costs assume the original S4–S12 plan is unchanged. No immediate cost saving is assumed from the scope deferral because the core team and time horizon remain stable. Reassess if release support, dependency response or specialist cost changes.

## 7. Product outcome position

No production release has occurred. Customer and business KPI actuals remain unmeasured. Test telemetry, dashboard reconciliation and completion evidence do not constitute production outcome evidence. No availability target, accessibility compliance certification, security sign-off or release authorization is implied.

## 8. Supporting records

- [Sprint 3 execution and recovery forecast workbook](./Sprint-3-Execution-and-Recovery-Forecast.xlsx)
- [Sprint 1–2 delivery and investment review](./Sprint-1-2-Delivery-and-Investment-Review.md)
- [Initial capacity and cost plan](./Sprint-Capacity-Cost-and-Forecast.xlsx)
- [Initial product backlog](../02-Product-Planning/Product-Backlog-and-Prioritization.xlsx)
- [Release strategy](../02-Product-Planning/Product-Roadmap-and-Release-Strategy.md)

The latest workbook is a cumulative snapshot through S3. Retain earlier planning and execution snapshots for traceability; do not aggregate their totals with this snapshot.
