# Project Nova — R2 Discovery and Prioritization Decision

**Review date:** 15 March 2026  
**Decision owner:** Product Owner  
**Decision ID:** DEC-005  
**Technical assessment:** ADR-001 (proposed; review S6)  
**Status:** Backlog ordering approved; implementation and release scope pending

> Synthetic case-study evidence. Feedback counts, interface observations, estimates and decisions are simulated and do not represent actual customer research or system records.

## 1. Customer evidence

Early qualitative feedback review, 02–12 March: 120 unique eligible feedback records across service contacts and voluntary digital feedback. Each record assigned one primary theme; duplicate records removed. This convenience sample is not a representative survey or a measure of incidence across customers.

| Primary theme | Records | Share of sample |
|---|---:|---:|
| Refund stage and timing unclear | 46 | 38.3% |
| Return initiation / eligibility friction | 29 | 24.2% |
| Proactive updates requested | 23 | 19.2% |
| Order visibility improvements | 12 | 10.0% |
| Other | 10 | 8.3% |
| **Total** | **120** | **100.0%** |

Feedback covers existing post-purchase journeys; R2 functionality is not live. It informs ordering but does not establish causality, business impact or a change against the six-month KPI baselines.

## 2. Discovery findings

| Evidence | Finding | Implication |
|---|---|---|
| E-018 (NOVA-011) | Journey workshop mapped eligibility, initiation, tracking and refund questions | Maintain core return resolution; prioritize refund transparency |
| E-020 (NOVA-012) | Sandbox supports refund stage and update timestamp; reliable customer-specific ETA not guaranteed; stale/unknown states possible | Separate verified status from estimated timing; validate write contract/idempotency before initiation |
| E-019 (NOVA-017) | Order exception event and consent model reviewed; refund event trigger not confirmed | Notification implementation subject to event and consent verification |

DEP-002 and DEP-003 remain At risk. Sandbox discovery is not evidence of production interface readiness.

## 3. Technical approach — ADR-001

**Context:** Customer-facing refund status must not expose unverified timing, raw internal error codes or another customer's data.

| Option | Assessment |
|---|---|
| Direct source display | Lower implementation effort, but inconsistent/unknown states and missing ETA can mislead |
| Normalized status adapter | Adds explicit mapping, freshness checks, safe fallback and contract-test work; preserves verified status |
| Defer refund visibility | Avoids technical dependency in R2 but delays the highest-frequency reviewed feedback theme |

**Proposed approach:** Normalized adapter (NOVA-029) followed by customer-facing NOVA-016. Source service remains authoritative; display supported stage and last update where reliable, omit ETA where not reliable, and provide approved unknown/stale fallback. Engineering and Returns team to validate interface, failure semantics, authorization and telemetry with Architecture as needed in S6. No architecture exception or production approval implied.

```mermaid
flowchart LR
    UI[Customer self-service] --> API[Nova service]
    API --> AD[Proposed status adapter]
    AD --> RET[Returns / Refund service]
    AD --> OBS[Privacy-safe telemetry and monitoring]
    AD --> FB[Unknown / stale fallback]
    RET -. Event contract pending .-> NOT[Notification platform]
```

Conceptual interface view; not an as-built architecture.

## 4. DEC-005 — Backlog ordering

Product Owner approved prioritizing NOVA-016 (refund visibility) and its prerequisite NOVA-029 (5 SP) ahead of lower-value candidates. Core digital return initiation remains a priority. Mandatory safe fallback, authorization, accessibility, privacy and regression controls are retained regardless of optional scope trade-offs.

| Open R2 order | PBI | Current SP | Key prerequisite / intent |
|---:|---|---:|---|
| 1 | NOVA-016 Refund stage, timing and exceptions | 5 | NOVA-029 before implementation; no fabricated ETA |
| 2 | NOVA-029 Refund status normalization adapter | 5 | DEP-002 contract verification |
| 3 | NOVA-013 Return eligibility | 5 | Verified eligibility contract |
| 4 | NOVA-014 Digital return initiation | 8 | Write/idempotency and authorization rules |
| 5 | NOVA-015 Return tracking | 5 | Supported state transitions |
| 6 | NOVA-021 Regression automation | 5 | Integrate with feature work; protect quality |
| 7 | NOVA-018 Order exception notification | 5 | Event/consent validation |
| 8 | NOVA-019 Return/refund progress notification | 3 | DEP-003 refund event contract |
| 9 | NOVA-020 Enhanced exception guidance | 3 | Optional enhancement beyond mandatory fallback |
| | **Remaining R2 candidate scope** | **44** | |

Developers' estimates are synthetic initial relative estimates from S5 refinement, not a commitment. All open candidates are Refined, not automatically Ready. NOVA-009 remains deferred; no R2 deferral authorized. R2 candidate estimate totals 55 SP including 11 SP completed discovery.

### NOVA-029 acceptance intent (pending refinement confirmation)

- Contract tests cover supported, unknown, stale and missing values, including service failure.
- Authorized requests retrieve only the eligible customer's refund status.
- Verified source stage and freshness are mapped to supported customer-facing states; unsupported values route to approved safe fallback.
- ETA is not synthesized when the source cannot provide reliable timing.
- Privacy-safe logs and telemetry capture mapping/fallback outcomes; relevant regression and mandatory controls pass.

## 5. Release scope review

R2 remains forecast for 26 April; remaining delivery scenario 30–39 SP versus 44 SP. Options for S6 planning:

| Alternative | Remaining scope | Trade-off |
|---|---:|---|
| Retain all candidates | 44 SP | Shortfall 5–14 SP |
| Defer NOVA-018/019/020 | 33 SP | Fits mean-based/high scenarios; low case still 3 SP short; notification outcome at risk |
| Defer release if mandatory controls cannot pass | 44 SP | Later customer benefit and potential downstream impact; escalate material horizon/funding change |

No scope reduction, release-date change or funding increase has been approved. ACT-009 owner: Product Owner with Developers; review at S6 planning. Technical approach remains proposed pending contract and control review.

## Supporting records

- [Sprint 5 execution and forecast](../03-Delivery-Management/Sprint-5-Execution-and-R2-Forecast.xlsx)
- [Product outcome framework](../00-Project-Overview/Product-Brief-and-Outcome-Framework.md)
- [Backlog policy](./Product-Backlog-Prioritization-and-Quality-Commitments.md)
