# Project Nova — R1 Release Readiness and Rollout

**Release:** R1 — Visibility Foundation  
**Authorization:** R1-GO, 27 February 2026, 16:00 IST  
**Full eligible rollout:** 01 March 2026, 10:00 IST  
**Reporting cut-off:** 01 March 2026, 18:00 IST  
**Status:** Live — stabilization open

> Synthetic scenario record. Test and monitoring values, evidence references, approvals and rollout events are simulated; no actual system logs or commercial deployment are represented.

## 1. Release content

R1 delivers supported order-status timeline, next-action visibility, actionable exception messaging, journey telemetry, outcome dashboard and operational logging/alerts. Revised candidate scope of 47 SP (nine PBIs, including technical discovery and quality work) is complete. Optional NOVA-009 (5 SP) remains deferred under ACT-003; mandatory mobile and accessibility controls are retained.

## 2. Readiness and authorization

| Control | Evidence / outcome | Authority |
|---|---|---|
| E-012 Operational logging | Correlated privacy-safe logs, alert routing and support verification passed | DevOps / Ops |
| E-013 Performance | 200 concurrent users, p95 2.64s (≤3s), 0.60% errors (≤1%) | QE / Engineering |
| E-014 / QG-005 | Mandatory supported mobile, accessibility and privacy checks complete | UX / QE / Privacy |
| E-015 / DEP-001 | Order API, exception mapping, authorized access and fallback verified | Engineering / Order team |
| QG-001 | Zero open Sev-1 defects at authorization; zero open recorded test defects | QE / Ops |
| QG-002 | Zero unresolved critical security/privacy findings | Security / Privacy |
| E-016 / QG-004 | All 3 defined R1 journey types have required telemetry; pre-production and production verification complete | Analytics |
| QG-003 | Pre-release operational monitoring and resilience checks passed; production availability monitored after deployment | Ops |
| E-017 / DEP-006 | Named support coverage, runbook, feature flag rollback and escalation rehearsal verified | Ops / Release Mgmt |

**R1-GO decision:** Enterprise Release / Change Governance authorized staged exposure on 27 February after mandatory controls were verified. No control waiver. Product Owner and Engineering/Ops recommended release; authorization is separate from Sprint completion. Production availability for the new release cannot be established by pre-production testing.

## 3. Rollout execution

All timestamps IST; exposure means percentage of eligible customers, not all customers of the enterprise.

| Date/time | Stage | Exposure | Decision / evidence |
|---|---|---:|---|
| 27 Feb 16:00 | Authorization | 0% | R1-GO; mandatory gates passed |
| 27 Feb 18:00 | Pilot | 10% | Production smoke and telemetry checks passed |
| 28 Feb 12:00 | INC-001 resolution | 10% | Sev-3 alert categorization corrected and support receipt confirmed; no customer impact observed for this incident |
| 28 Feb 18:00 | Expand | 50% | Pilot p95 2.70s; error 0.70%; no Sev-1/2 |
| 01 Mar 10:00 | Full eligible rollout | 100% | Prior stage p95 2.80s; error 0.60%; no Sev-1/2 |
| 01 Mar 18:00 | Reporting cut-off | 100% | Full-stage p95 2.75s; error 0.70%; no open rollout incidents |

**Stage controls:** Hold expansion if p95 exceeds 3 seconds or error rate exceeds 1% continuously for 15 minutes. Disable exposure flag for Sev-1/2, critical control breach or failed recovery; resume only after correction and governance-aligned revalidation. No rollback was required. These are scenario-specific thresholds; the 60-minute pre-production workload is not equivalent to live traffic.

## 4. Initial monitoring and stabilization

- 48-hour mixed-exposure service observation (27 February 18:00–01 March 18:00): 2,880 minutes, two unavailable probe-minutes; observed availability 99.93%, above 99.7% target for this short interval. MON-001 recovered; customer impact not established. Only eight hours at full eligible exposure; no claim of sustained SLO attainment.
- Telemetry coverage: 3/3 defined R1 journey types (status, next action, exception guidance); coverage does not imply KPI improvement.
- One recorded Sev-3 rollout incident INC-001, closed before 50% exposure; zero Sev-1/2 incidents, zero open rollout incidents at cut-off.
- Stabilization ACT-006 remains open. Review on 08 March: confirm incident position, availability trend, support acceptance and handover. Defer exit if mandatory controls or support criteria fail. NOVA-028 final BAU handover remains future work.

## 5. Measurement activation

First full eligible exposure cohort: 02–29 March (28 days). The seven-day assisted-contact attribution window for the last cohort entries matures on 05 April. Validate denominators, event deduplication, comparable population and survey sample sufficiency before reporting product outcomes. Track R1-only cohorts separately from overall Nova metrics. Returns/refunds and notification changes are not in R1. No post-release product actuals are reported at this cut-off.

## Supporting records

- [Execution and forecast workbook — Release Readiness, Test and Monitoring, Rollout Log, Outcome Measurement](../03-Delivery-Management/Sprint-4-Execution-and-R1-Forecast.xlsx)
- [Sprint 4 delivery and investment review](../03-Delivery-Management/Sprint-4-Delivery-and-Investment-Review.md)
- [Product metrics baseline and targets](../00-Project-Overview/Product-Metrics-Baseline-and-Targets.xlsx)
