# Project Nova — R3 Scope Prioritization and Forecast

**Decision:** DEC-007 | **Date:** 26 April 2026 | **Authority:** Product Owner, with Developers, Delivery Lead, Operations and Finance consulted  
**Target:** R3 — Optimization and Scale, 21 June 2026 | **Confidence:** Medium / Amber

> Synthetic portfolio decision. Candidate estimates and sequencing are forecasts, not Sprint commitments.

## 1. Candidate reconciliation

R1 delivered 47 SP and R2 delivered the revised 44 SP. The original R3 candidates were previously unestimated; Developers refined them at Sprint 8 review. Four deferred PBIs from earlier releases are returned to the evaluation pool. No original backlog ID is removed.

| PBI | Candidate | SP | Decision | Rationale |
|---|---|---:|---|---|
| NOVA-009 | Optional order-status mobile enhancements | 5 | Defer | Mandatory supported mobile controls already retained |
| NOVA-018 | Order exception notification | 5 | R3 | Restore proactive communication value |
| NOVA-019 | Return/refund progress notification | 3 | R3 | Reduce informational customer effort |
| NOVA-020 | Enhanced return/refund exception guidance | 3 | Defer | Optional enhancement; required safe guidance retained |
| NOVA-022 | Notification preferences | 5 | R3 | Customer consent and preference control |
| NOVA-023 | Contextual self-service help | 5 | R3 | Address journey failure points |
| NOVA-024 | Personalized next-best guidance | 8 | Defer | Higher effort and profile/consent complexity; validate basic guidance first |
| NOVA-025 | Outcome experiment | 5 | R3 | Test status-page content on a controlled cohort |
| NOVA-026 | Accessibility hardening | 5 | R3 | Protect released journeys |
| NOVA-027 | Performance and resilience hardening | 5 | R3 | Protect peak-traffic operation |
| NOVA-028 | Operational runbook and BAU handover | 5 | R3 | Sustained operational ownership |
| **Total** | **11 candidates** | **54** | **38 R3 / 16 deferred** | |

The 38 SP of originally planned R3 candidates plus 16 SP from prior deferrals yield 54 SP. DEC-007 selects eight items (38 SP) and retains three items (16 SP) for post-horizon prioritization. Optional NOVA-009 and NOVA-020 remain deferred; NOVA-024 moves from R3 candidate to post-horizon candidate. NOVA-018 and NOVA-019 re-enter the release forecast. Mandatory accessibility, privacy, security, resilience, regression, safe fallbacks and operational controls cannot be deferred.

## 2. Capacity and alternatives

Eight Sprints achieved 91 SP. Observed minimum 10 SP, mean 11.375 SP, maximum 13 SP. Four Sprints remain.

| Option | Target SP | Assessment |
|---|---:|---|
| Retain all candidates | 54 | Exceeds even descriptive high forecast of 52 SP |
| Defer NOVA-009 and NOVA-024 | 41 | Fits mean but exceeds low forecast; limited allowance for R2 support |
| **Select eight candidates** | **38** | Fits 40 SP low forecast with 2 SP descriptive headroom; retains notification value and controls |
| Defer notification rollout | Reduced scope | Contingency if consent or event contract verification fails; reassess KPI exposure |

Descriptive low / mean / high capacity is 40 / 45.5 / 52 SP; 38 SP leaves headroom of 2 / 7.5 / 14 SP. Observations do not establish statistical confidence or capacity guarantees. R2 stabilization support is expected in S9; validate availability at planning. No fixed story-point-to-person-day conversion is assumed.

## 3. Target sequencing

| Sprint | Dates | Target candidate PBIs | SP |
|---|---|---|---:|
| S9 | 27 Apr–10 May | NOVA-022, NOVA-026 | 10 |
| S10 | 11–24 May | NOVA-018, NOVA-019 | 8 |
| S11 | 25 May–07 Jun | NOVA-023, NOVA-025 | 10 |
| S12 | 08–21 Jun | NOVA-027, NOVA-028 | 10 |

Each Sprint selection remains subject to current readiness and capacity. DEP-003 event identity, versioning, delivery channel and consent rules were agreed for implementation on 24 April; integration verification remains pending. DEP-004 preference ownership and consent integration must be verified before preference completion and notification rollout. Notifications must enforce approved consent and avoid duplicate delivery. Mandatory controls for every increment remain in Definition of Done; NOVA-026 and NOVA-027 are additional hardening, not permission to postpone basic controls.

## 4. Outcome and funding position

Notification KPI exposure was delayed under DEC-006. R3 restores notification candidates, but product outcome evidence requires actual authorized exposure and matured measurement. NOVA-025 will require approved experiment design, exposure control and a defined measurement window; no result is assumed.

Original ₹117.00 lakh plan, ₹125.00 lakh authorization and June horizon remain unchanged. Forecast ₹120.01 lakh including ₹0.60 lakh estimated future adjustments; headroom ₹4.99 lakh. Forecast is ₹0.99 lakh below the ₹121 lakh watch threshold. Monitor specialist costs and R2 stabilization support; funding breaches or material horizon changes require escalation.

**Decision:** Proceed with adaptive R3 planning at 38 SP, Medium / Amber confidence. Revisit at S9 review and defer rollout if release prerequisites are unmet.

[Delivery review](../03-Delivery-Management/Sprint-8-Delivery-and-Investment-Review.md) · [R3 forecast and backlog snapshot](../03-Delivery-Management/Sprint-8-Execution-R2-Release-and-R3-Forecast.xlsx) · [Earlier R2 scope decision](./R2-Architecture-and-Scope-Decision.md)

