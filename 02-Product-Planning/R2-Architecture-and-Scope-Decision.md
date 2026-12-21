# Project Nova — R2 Architecture and Scope Decision

**Cut-off:** 29 March 2026 | **ADR-001:** Approved for implementation, 17 March | **DEC-006:** Approved, 16 March  
> Synthetic technical and governance evidence. No actual commercial system or source code is represented.

## 1. ADR-001 — Refund read interface

**Owners:** Engineering; Architecture and Returns service consulted.  
**Context:** Source supports refund stage and update timestamp, but does not consistently supply reliable customer-specific completion dates. Unknown and stale states occur. Refer to [S5 discovery](./R2-Discovery-and-Prioritization-Decision.md).

| Alternative | Assessment |
|---|---|
| Direct source display | Lower effort; exposes inconsistent states and potentially misleading timing |
| Normalize read response | Explicit state mapping, freshness checks, controlled failure behavior; additional adapter effort |
| Defer refund visibility | Avoids integration risk but delays high-value customer capability |

**Decision:** Implement NOVA-029 and NOVA-016 using a normalized read adapter. Returns service remains authoritative. Only verified supported stages and timestamps may be displayed; omit ETA unless the source provides reliable timing. No independent refund calculation or write behavior is introduced. Architecture approval covers implementation; enterprise production authorization remains separate.

```mermaid
flowchart LR
  UI[Customer self-service UI] --> NS[Nova service: access check]
  NS --> AD[Refund read adapter]
  AD --> RS[Returns / Refund source]
  AD --> MAP[State mapping and freshness check]
  MAP --> UI
  MAP --> OBS[Sanitized telemetry]
  RS -. write contract pending .-> WR[Return initiation]
```

Conceptual interface view of simulated implementation; not a production deployment diagram.

## 2. Interface contract and acceptance evidence

Illustrative source fields: refund stage, last update timestamp, optional verified ETA. An authenticated request is checked against order ownership before data retrieval. Unknown or stale data uses an approved generic fallback; internal codes are not displayed. The synthetic integration test contract uses a 15-minute freshness threshold and a 2-second source timeout; these are project-specific assumptions, not measured production SLAs.

| Evidence | Scenario | Simulated result |
|---|---|---|
| CT-01 | Supported stage | Mapped to approved customer stage |
| CT-02 | Unknown state | Generic fallback; sanitized mapping event |
| CT-03 | Timestamp older than 15 minutes | Status unavailable; no false freshness |
| CT-04 | Source timeout | Bounded timeout and safe fallback |
| CT-05 | Cross-customer request | Denied; no refund payload |
| CT-06 | Missing reliable ETA | No ETA displayed |
| CT-07 | Supported stage/time | Verified values displayed |
| CT-08 | Sensitive source payload | Sanitized telemetry only |
| CT-09 | Mobile/accessibility regression | Passed after DEF-005 correction |

NOVA-029 (E-021) and NOVA-016 (E-022) Done in integrated pre-production. Test observations are simulated, not executable automated test logs. Production integration verification, performance and release checks remain pending. No write contract or notification event readiness inferred from read-interface acceptance.

## 3. DEC-006 — Release scope

**Authority:** Product Owner, with Developers and delivery governance consulted.  
**Decision:** Defer NOVA-018 (5 SP), NOVA-019 (3 SP), NOVA-020 (3 SP) to post-R2 candidate backlog. Retain NOVA-013/014/015/016/021/029 and completed discovery. Maintain mandatory fallback, access control, accessibility, regression and operational requirements. No deletion, funding increase or date change.

| Option at S6 planning | Assessment |
|---|---|
| Keep 44 remaining SP | 5–14 SP forecast shortfall |
| Defer 11 optional SP | 33 remaining SP; fits mean/high S5 scenarios; selected |
| Delay release | Protects controls if readiness fails; later customer value |

Notification engagement improvement is exposed to delay; target unchanged. Deferred items require reassessment alongside R3 candidates and existing deferred NOVA-009. No R3 commitment created. At S6 close, 23 SP remain in revised R2 scope; forecast 20–26 SP over S7–S8. Release remains Amber.

## 4. Dependency review

| Dependency | Current position | Next control |
|---|---|---|
| DEP-002 | Read interface verified in integration; overall At risk | Confirm write contract, idempotency, authorized initiation, duplicate and timeout behavior before NOVA-014 selection |
| DEP-003 | Refund event contract unresolved | Confirm event identity, consent and delivery rules before notification implementation |
| DEP-006 | R2 production readiness pending | Review mandatory readiness and authorization before rollout |

[Delivery review](../03-Delivery-Management/Sprint-6-Delivery-and-Investment-Review.md) · [Contract test and decision register](../03-Delivery-Management/Sprint-6-Execution-and-R2-Recovery-Forecast.xlsx)
