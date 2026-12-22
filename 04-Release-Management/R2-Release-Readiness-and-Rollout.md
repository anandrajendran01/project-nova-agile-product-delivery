# Project Nova — R2 Release Readiness and Rollout

**Release:** R2 — Self-Service Resolution Expansion  
**Authorization:** R2-GO, 24 April 2026, 16:00 IST  
**Full eligible exposure:** 26 April 2026, 10:00 IST  
**Reporting cut-off:** 26 April 2026, 18:00 IST  
**Status:** Live — stabilization open

> Synthetic test, authorization and rollout evidence. No actual system logs or commercial deployment are represented.

## 1. Release content

Revised R2 scope of 44 SP is Done (nine PBIs including discovery, refund adapter and regression). Customer-facing capabilities are digital return eligibility, initiation with transaction-integrity controls, return progress and next action, and verified refund-stage visibility. NOVA-018/019/020 (11 SP) are excluded by DEC-006; notification rollout requires a separate decision. Mandatory error guidance, accessibility, privacy, security and fallback controls remain included.

## 2. Readiness and decision

| Control | Simulated evidence | Authority |
|---|---|---|
| QG-001 | Zero open Sev-1/2 and zero open recorded test defects; 48/48 critical-journey regression tests passed (E-026) | QE / Ops |
| QG-002 | Zero unresolved critical security/privacy findings; ownership, access and log review passed (E-027) | Security / Privacy |
| QG-003 | 200 concurrent users for 60 min, p95 2.82s (≤3s), error rate 0.70% (≤1%); pre-release monitoring/resilience verified (E-028) | Engineering / Ops |
| QG-004 | 3/3 R2 defined journey types instrumented (E-029); production smoke verifies coverage | Analytics |
| QG-005 | Mandatory supported mobile, keyboard, screen-reader and privacy checks passed (E-027) | UX / QE / Privacy |
| DEP-002 | Integrated eligibility, idempotency, authoritative write reconciliation, tracking and refund read controls verified (E-025/026) | Returns / Engineering |
| DEP-006 | Support coverage, alert routing, operational runbook, exposure rollback and reconciliation rehearsal verified (E-030) | Operations / Release |

DEF-007, an internal label exposed for unknown tracking state, was corrected and retested on 21 April. No unresolved gate or control waiver. Product Owner and Engineering/Ops recommend staged GO; **Enterprise Release / Change Governance authorizes R2-GO on 24 April**. Pre-production tests do not establish production availability.

## 3. Staged rollout

Exposure is the share of the eligible R2 population, not the entire enterprise customer population. R1 remains active.

| Date/time IST | Stage | Exposure | Evidence / decision |
|---|---|---:|---|
| 24 Apr 16:00 | Authorization | 0% | R2-GO |
| 24 Apr 18:00 | Pilot | 10% | Production smoke and all three R2 journey telemetry checks passed |
| 25 Apr 18:00 | Expand | 50% | Pilot p95 2.80s, 0.70% errors, no Sev-1/2 |
| 26 Apr 10:00 | Full eligible exposure | 100% | Prior stage p95 2.88s, 0.80% errors, no Sev-1/2 |
| 26 Apr 18:00 | Cut-off | 100% | Full stage p95 2.85s, 0.70% errors, no open rollout incidents |

Hold expansion if p95 exceeds 3 seconds or error rate exceeds 1% continuously for 15 minutes. Disable R2 exposure on a Sev-1/2 incident, critical control breach, detected duplicate or unauthorized write, or failed recovery. Operations coordinates decision and restoration after correction, verified integrity and governance-aligned revalidation.

Disabling a feature flag prevents new R2 interactions; it does not reverse previously accepted return transactions. Preserve the authoritative Returns record, reconcile unresolved transactions using existing request identity, and route affected customers to approved support. Do not blindly retry with a new key. Existing R1 exposure remains independent where safe. No rollback was required in this scenario.

## 4. Initial monitoring and stabilization

- Mixed-exposure observation: 24 April 18:00–26 April 18:00 IST, 2,880 probe-minutes, three unavailable probe-minutes. Observed availability = (2,880 − 3) / 2,880 = **99.90%** (rounded); above the 99.7% target for this specific window only.
- MON-002 recovered; customer impact not established. Zero recorded Sev-1/2 incidents and zero open rollout incidents at cut-off. Full exposure is only eight hours; sustained availability and stabilization are not established.
- R2 telemetry coverage: 3/3 (eligibility/initiation, return progress, refund visibility); R1 measurements remain separate.
- ACT-012 remains open; Operations to review at 03 May 10:00 IST or later after seven full-exposure days. Confirm availability, incident position, transaction reconciliation and support acceptance before stabilization exit. Final initiative BAU handover (NOVA-028) is separate.

## 5. Outcome measurement

The first comparable 28-day R2 full-exposure cohort is 27 April–24 May. Seven-day assisted-contact attribution matures on 31 May. Analytics will establish comparable pre-release eligible population, deduplicate events, reconcile return completion and abandonment denominators, and validate survey samples. R2 outcome results are pending. Existing validated R1 outcomes are not evidence of R2 success; notifications have not been released.

[Execution, readiness and rollout workbook](../03-Delivery-Management/Sprint-8-Execution-R2-Release-and-R3-Forecast.xlsx) · [Sprint 8 delivery review](../03-Delivery-Management/Sprint-8-Delivery-and-Investment-Review.md) · [R2 transaction integrity](../02-Product-Planning/R2-Return-Initiation-Transaction-Integrity.md) · [Product metric definitions](../00-Project-Overview/Product-Metrics-Baseline-and-Targets.xlsx)

