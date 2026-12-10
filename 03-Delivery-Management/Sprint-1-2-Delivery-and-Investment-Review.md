# Project Nova — Sprint 1–2 Delivery and Investment Review

**Reporting cut-off:** 01 February 2026 (synthetic project calendar)  
**Overall delivery position:** Amber — R1 scope at risk  
**Investment position:** Within authorization; monitor variance  
**Production releases:** None

> All execution records, test evidence, cost actuals and dates are simulated. Evidence IDs refer to the scenario records in the accompanying workbook, not real test-system exports.

## 1. Delivery calendar

The six-calendar-month authorization runs 01 January–30 June 2026. Twelve consecutive two-week Sprints run 05 January–21 June. Mobilization (01–04 January) and final operational transition (22–30 June) sit outside the Sprint cadence. Their costs are included in the existing ₹117.00 L plan; no additional funding or extra Sprint is assumed. See the Calendar sheet of the [execution workbook](./Sprint-1-2-Execution-and-Forecast.xlsx).

R1, R2 and R3 forecast anchors are the ends of Sprints 4, 8 and 12 (01 March, 26 April and 21 June respectively). Actual production timing remains subject to readiness and authorization.

## 2. Sprint results

| Measure | S1 (05–18 Jan) | S2 (19 Jan–01 Feb) |
|---|---:|---:|
| Planned available Developers' person-days | 70 | 69 |
| Actual available Developers' person-days | 68 | 67 |
| Selected SP | 11 | 18 |
| Completed SP | 11 | 13 |
| Returned SP | 0 | 5 |
| Completion rate | 100% | 72.2% |
| Sprint Goal | Achieved | Achieved |
| Completed PBIs | 3 | 2 |
| New test defects | 0 | 2 |
| Test defects closed | 0 | 1 |
| Open test defects at close | 0 | 1 |
| Planned cost (₹ L) | 9.50 | 9.40 |
| Actual cost (₹ L) | 9.55 | 9.65 |

Cumulative completion: 24 of 29 selected SP (82.8%); returned work: 5 SP (17.2%). Both Sprint Goals were achieved. Point totals include completed discovery and quality work; they do not represent customer-facing feature output alone.

### Sprint 1 — Measurement and feasibility foundation

**Sprint Goal:** Establish measurement, validate the order API and establish the accessibility baseline.

Selected NOVA-001 (5 SP), NOVA-002 (3 SP) and NOVA-006 (3 SP). These were the only PBIs confirmed Ready at planning. The selected 11 SP was below the original 14–18 SP planning assumption; the team did not select unready customer-facing stories merely to fill capacity.

Review evidence:
- E-001: Core journey start, completion and exception events integrated into the test-environment Increment; schema and test events validated.
- E-002: Representative Order Management payloads reviewed; supported status, timing and exception mappings and fallback rules recorded.
- E-003: Targeted journey accessibility baseline documented; findings recorded for refinement. This assessment does not certify release compliance.

All selected work met its applicable completion criteria. The telemetry changes formed an integrated product Increment; the API spike and accessibility assessment were completed learning/quality outputs.

**Retrospective action ACT-001:** Confirm status mapping and test payloads before customer-story selection. Closed at S2 planning.

### Sprint 2 — Initial order visibility

**Sprint Goal:** Enable customers to see supported order milestones and next actions in the integrated Increment.

NOVA-003 and NOVA-004 were reassessed following E-002 and confirmed Ready. NOVA-007 was refined before selection with acceptance criteria: dashboard reports eligible test journey starts and completions, counts unique journey IDs, reconciles totals against controlled test data, and excludes unauthorized personal data. The team selected 18 SP after inspecting the available work and capacity; this was a planning forecast, not a commitment to complete every item.

Review evidence:
- E-004 / NOVA-003 (8 SP): Authorized order access, ordered milestones and unavailable-status fallback tested; telemetry validated. DEF-001 (incorrect status mapping) corrected and retested.
- E-005 / NOVA-004 (5 SP): Supported next actions and timing displayed; missing estimates handled without misleading information.
- E-006 / NOVA-007 (5 SP): Dashboard aggregation produced duplicate journey counts during validation. DEF-002 remains open. Item not Done; entire 5 SP returned to the Product Backlog for refinement. No partial point credit.

The integrated order visibility Increment met its applicable completion criteria. The monitoring dashboard was not necessary to the narrow S2 Sprint Goal, but remains necessary for credible R1 measurement. No production authorization or deployment occurred.

**Retrospective action ACT-002:** Analytics Engineer and Quality Engineer to add duplicate-event regression scenarios and reconcile unique journey IDs; review during S3. DEF-002 must be resolved before NOVA-007 can be completed.

## 3. Backlog and dependency position

Five of the original 28 PBIs are complete; 23 remain open, including unestimated later-horizon candidates. No new scope, estimate changes or approved deferrals at this cut-off.

| R1 remaining PBI | SP | Position |
|---|---:|---|
| NOVA-005 | 8 | Ready after API discovery; approved exception messages and unknown-code fallback tests agreed |
| NOVA-007 | 5 | Returned; refine validation and resolve DEF-002 |
| NOVA-008 | 5 | Refined; confirm operational acceptance criteria |
| NOVA-009 | 5 | Refined; conditional deferral candidate |
| NOVA-010 | 5 | Refined; confirm performance-test prerequisites |
| **Total** | **28** | |

R2 discovery NOVA-011 (3 SP) and NOVA-012 (5 SP) remains pending. No detailed estimates have been assigned to later R2/R3 candidates.

DEP-001 (Order Management): API discovery complete; exception delivery remains pending. DEP-005 (Analytics): platform available; DEF-002 is an internal dashboard issue. DEP-006 (release/support): confirm production slot and operational readiness by R1. Other dependencies retain their initial planning position.

## 4. Release forecast

Original R1 candidate scope: 52 SP. Completed: 24 SP. Remaining: 28 SP. The original planning assumption of 14–18 SP per Sprint has not been validated.

Observed completed SP: 11 and 13; mean 12. Illustrative S3–S4 delivery range based on those observations: 22–26 SP (base 24). This is a two-observation scenario range, not a statistical prediction or probability of success. Readiness and work mix differ across Sprints; planned available Developers' capacity for S3 and S4 is 68 and 65 person-days.

| Scenario | Low | Base | High |
|---|---:|---:|---:|
| Delivery over S3–S4 (SP) | 22 | 24 | 26 |
| Gap against unchanged 28 SP | 6 | 4 | 2 |
| Gap against proposed 23 SP | 1 | -1 | -3 |

Positive gap indicates insufficient forecast delivery. Negative gap indicates nominal capacity in excess of scenario scope, not guaranteed completion.

**R1 confidence:** At risk / Low; retain S4 as the planning anchor pending scope and readiness review.

**Decision ACT-003 — pending Product Owner and team review at S3 planning:**

- Maintain 28 SP: forecast gap remains 2–6 SP; assess release timing if scope cannot safely be delivered.
- Consider deferring NOVA-009 (5 SP) only if existing mobile behavior and mandatory accessibility controls meet release requirements. Preserve NOVA-005, NOVA-007, NOVA-008 and NOVA-010 (23 SP combined); the low scenario still has a 1 SP gap.
- Move R2 discovery beyond S4 if needed to protect R1. Reassess R2 forecast impact.
- If mandatory quality or telemetry cannot be satisfied, recommend a narrower safe release or deferral through release governance. Do not waive controls or extend Sprints.

No scope decision has been approved. R2 remains Medium, under review; R3 remains Low to Medium.

## 5. Investment review

All amounts in ₹ lakh.

| Measure | Position |
|---|---:|
| Authorized investment | 125.00 |
| Original planned consumption | 117.00 |
| Planned through S2 | 18.90 |
| Actual through S2 | 19.20 |
| Actual less planned (adverse) | 0.30 |
| Remaining forecast (S3–S12, unchanged plan) | 98.10 |
| **Forecast total cost** | **117.30** |
| **Forecast headroom** | **7.70** |
| Early-warning threshold | 121.00 |

Platform and specialist actuals exceeded plan by ₹0.06 L and ₹0.24 L respectively. Core-team costs remain as planned. No additional specialist expenditure has been authorized for defect resolution. Forecast assumes the remaining cost plan is unchanged; revise if corrective work changes expenditure. Forecast is below the early-warning threshold and investment authorization.

## 6. Product outcome and quality position

No production release has occurred. Six customer/business KPI actuals remain unmeasured. Test-environment telemetry validation does not constitute production KPI evidence or demonstrate benefits.

No open critical defects are recorded in the completed Increment; one open test defect blocks NOVA-007. Release-level security, privacy, accessibility, availability, operational support and telemetry coverage assessments remain pending. No release authorization is implied.

## 7. Required actions before S3 selection

| Action | Owner | Review point |
|---|---|---|
| Refine NOVA-007 and agree deduplication regression and reconciliation evidence | Analytics Engineer / QE | S3 planning and review |
| Confirm acceptance criteria and dependencies for remaining R1 PBIs | Product Owner / Developers | S3 planning |
| Evaluate scope and release scenarios; record actual PO decision | Product Owner | S3 planning |
| Reassess R2 discovery sequencing | Product Owner / Developers | S3 planning |
| Confirm R1 release window and operational support | DevOps / Release Management | Before R1 authorization |
| Review cost and forecast changes | Delivery Lead / Finance | Next Product & Investment Review |

## 8. Supporting records

- [Sprint 1–2 execution and forecast workbook](./Sprint-1-2-Execution-and-Forecast.xlsx): PBI-level simulated evidence, complete backlog status snapshot, capacity, financial forecast, actions and calendar.
- [Initial Product Backlog](../02-Product-Planning/Product-Backlog-and-Prioritization.xlsx): initial estimates and priority ordering retained.
- [Initial capacity and cost plan](./Sprint-Capacity-Cost-and-Forecast.xlsx): original planning assumptions retained for comparison.
- [Release strategy](../02-Product-Planning/Product-Roadmap-and-Release-Strategy.md)

The execution workbook records status as of S2 close; the initial planning workbooks remain reference snapshots. Where readiness was corrected before S1, the execution workbook applies that corrected pre-S1 classification. Do not sum the snapshot with the initial backlog as additional scope.
