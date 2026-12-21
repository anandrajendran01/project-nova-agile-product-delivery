# Project Nova — R2 Return Initiation Transaction Integrity

**ADR-002:** Approved for implementation, 30 March 2026 before Sprint 7 selection  
**Verification cut-off:** 12 April 2026 | **Owners:** Engineering / Returns service; Architecture and QE consulted

> Synthetic technical decision and integration evidence. No production implementation or executable test logs are represented.

## 1. Decision and scope

DEP-002 remained at risk at Sprint 6 close because the refund read interface was verified but the return initiation write rules were not agreed. ADR-002 establishes the write contract for NOVA-013 (eligibility, 5 SP) and NOVA-014 (initiation, 8 SP). ADR-001 continues to govern refund reads.

| Alternative | Decision |
|---|---|
| Client-side duplicate prevention only | Rejected: retries, concurrent requests and ambiguous source responses remain possible |
| Source-authoritative initiation with idempotency | Selected: stable request identity, source-side atomic deduplication and reconciliation |
| Defer digital initiation | Retained as contingency if mandatory write controls cannot be verified |

Returns service remains authoritative for eligibility, creation and return status. Nova does not calculate refund entitlement, create a local authoritative return, or mark an unresolved request successful.

## 2. Agreed interface behavior

- Recheck authenticated customer ownership, order-line eligibility and permitted quantities on the source at write time.
- Bind the idempotency key to the authenticated customer, operation and normalized payload. Reuse the same key for a retry of the same intent.
- Source atomically associates an accepted request with its authoritative return ID. Same key and same payload resolve to the existing result; a different payload with the same key returns a conflict without mutation. Concurrent duplicate requests must not create a second return.
- Source also enforces business eligibility and prevents duplicate active return quantities, including requests using different keys.
- On an uncertain timeout, show a pending/unknown state, not a success message. Reconcile using the same request identity before a retry or new attempt. Synthetic contract assumes a 24-hour idempotency retention window; beyond that window, query source/support rather than blindly resubmitting.
- Show approved error guidance when rejected or unavailable; sanitize logs and correlate attempts without exposing customer identifiers or raw payloads.
- Confirmation and fallback must satisfy applicable mobile, keyboard and accessibility controls.

```mermaid
flowchart LR
  U[Customer UI] --> N[Nova service: authenticated access]
  N --> R[Returns service: eligibility and write]
  R --> A[Atomic key and return record]
  A --> Z[Authoritative result]
  Z --> N
  N --> U
  N -. ambiguous response: same-key reconciliation .-> R
```

## 3. Evidence at Sprint 7 close

| Evidence | Scenario | Simulated result |
|---|---|---|
| CT-10–11 | Eligible, ineligible and unavailable actions | Source-aligned decision; safe guidance |
| CT-12 | Unauthorized order | Rejected; no write |
| CT-13–14 | Identical replay and conflicting payload | Same return ID for identical replay; conflict for changed payload |
| CT-15 | Concurrent identical requests | One authoritative record |
| CT-16–17 | Timeout after or before commit | Same-key reconciliation; no duplicate |
| CT-18 | Source rejection | No false success or recorded successful write |
| CT-19 | Accessibility and sanitized telemetry | Passed after DEF-006 correction |

DEF-006 (confirmation focus not restored after retry) was fixed and retested on 08 April. E-023 and E-024 are accepted as integrated pre-production evidence. NOVA-013 and NOVA-014 meet applicable Done criteria; neither is deployed to production.

## 4. Dependency and release position

DEP-002 is resolved for implementation and pre-production integration. Production integration verification and authorization remain under DEP-006. R2 is still Amber because tracking, critical-journey automated regression, operational readiness, release controls and rollout authorization remain pending.

DEP-003 remains open for deferred notification candidates. No change to the R2 scope decision, financial authorization or target date.

[Previous architecture decision](./R2-Architecture-and-Scope-Decision.md) · [Sprint 7 review](../03-Delivery-Management/Sprint-7-Delivery-and-Investment-Review.md) · [Transaction test register](../03-Delivery-Management/Sprint-7-Execution-R2-Forecast-and-R1-Outcomes.xlsx)
