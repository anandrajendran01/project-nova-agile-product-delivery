# Project Nova — R2 Stabilization Exit

**Release:** R2 — Self-Service Resolution Expansion  
**Full eligible exposure:** 26 April 2026, 10:00 IST  
**Observation:** 26 April 10:00–3 May 10:00 IST (seven days)  
**Decision:** OPS-R2-EXIT, 3 May 2026 at 11:00 IST  
**Owner:** Operations / Production Support, with Engineering, QE and Product Owner consulted  
**Status:** Stabilization complete; accepted into ongoing service support

> Synthetic operational record. All probe results, incident records, reconciliation counts and acceptances are simulated.

## 1. Exit criteria and monitoring

The seven-day period starts at full eligible exposure, not the pilot authorization. It includes the eight full-exposure hours reported at S8 close. The earlier 48-hour mixed-exposure observation is not added to this window.

| Control | Criterion | Observed / evidence | Result |
|---|---|---|---|
| Observation period | Seven full-exposure days | 168 hours at 100% eligible exposure | Pass |
| Availability | ≥99.7% observed probe availability | 10,080 probe-minutes; 12 unavailable; 99.88% | Pass |
| Service performance | p95 ≤3 seconds, error rate ≤1%; no sustained breach requiring action | Window p95 2.79 s; error 0.75%; no 15-minute sustained breach | Pass |
| Incident position | No Sev-1/2 or open rollout incident | 0 Sev-1/2; 0 open rollout incidents | Pass |
| Return-write integrity | No unresolved transaction mismatch, duplicate authoritative record or unauthorized write | Reconciliation in section 2 | Pass |
| Telemetry | 3/3 R2 journey types | Eligibility/initiation, tracking, refund visibility verified | Pass |
| Support acceptance | Runbook, escalation, ownership and queue coverage confirmed | Operations verified on 3 May; no open critical handover action | Accepted |

Observed probe availability = (10,080 − 12) / 10,080 = 99.88095%. This is a single seven-day observation, not evidence of monthly SLO attainment. Aggregate p95 and error rate alone do not demonstrate the 15-minute threshold criterion; the simulated interval review separately found no sustained breach.

MON-003: transient read-route availability degradation on 30 April (12 unavailable probe-minutes; service recovered). Engineering and Operations reviewed recovery and alerts; customer impact not established. No feature rollback required. MON-002 from the mixed-exposure observation remains a separate closed record.

## 2. Return-write reconciliation

**Evidence E-034:** Operations and Returns Engineering reconciled distinct return-initiation request identities against the authoritative Returns service at exit. Repeat client attempts carry the existing request identity and are not counted as new transactions.

| Measure | Count |
|---|---:|
| Distinct request identities observed | 3,240 |
| Accepted request identities | 2,940 |
| Definitively rejected under business rules | 280 |
| Definitive technical failure with no accepted write | 20 |
| Unresolved disposition | 0 |
| Authoritative accepted records matched | 2,940 |
| Duplicate authoritative records | 0 |
| Unauthorized accepted writes | 0 |

Disposition reconciles: 2,940 + 280 + 20 + 0 = 3,240. Accepted identities less matched authoritative records = 0. E-034 confirms duplicate and authorization checks independently; equal totals alone do not establish transaction integrity. Definitive technical failures are resolved non-accepted writes, not successful self-service journeys. This request-level reconciliation is not the return/refund product completion KPI.

## 3. Support transition

| Responsibility | Owner / acceptance |
|---|---|
| Service alerts, incident triage and customer support routing | Operations |
| Order/Returns source-system escalation and write reconciliation | Returns Engineering / source service owner |
| Application defect remediation and change coordination | Nova Engineering within ongoing delivery |
| Product feedback and future backlog ordering | Product Owner |
| Outcome cohort validation | Analytics / Product Owner |

Operations accepted R2 service support on 3 May after reviewing incident history, alert routing, source reconciliation, access and runbook. No critical open handover actions. The approved exposure and reconciliation controls remain active. ACT-012 closed. Final initiative-wide operational handover and support ownership consolidation remain in NOVA-028.

At Sprint 9 cut-off (10 May, 18:00 IST), R2 remained live at full eligible exposure with no new recorded Sev-1/2 incident or open rollout incident following exit. No new availability rate is asserted for that subsequent period.

## 4. Outcome evidence status

The first 28-day comparable full-exposure R2 cohort runs 27 April–24 May. Assisted-contact attribution matures on 31 May. ACT-014 remains open; Analytics will validate eligible populations, events and denominators before reporting product impact. R2 stabilization acceptance does not establish outcome targets or causal product impact.

[Prior readiness and rollout](./R2-Release-Readiness-and-Rollout.md) · [S9 execution and reconciliation](../03-Delivery-Management/Sprint-9-Execution-R2-Stabilization-and-R3-Forecast.xlsx) · [R2 transaction integrity](../02-Product-Planning/R2-Return-Initiation-Transaction-Integrity.md)
