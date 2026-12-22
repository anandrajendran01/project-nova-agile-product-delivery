# Project Nova — R3 Notification Preferences and Accessibility

**Sprint:** S9, 27 April–10 May 2026 | **Cut-off:** 10 May 2026  
**PBIs:** NOVA-022 (5 SP), NOVA-026 (5 SP)  
**Status:** Done Increment; R3 production exposure not authorized

> Synthetic product, integration and quality evidence.

## 1. Notification preference capability (NOVA-022)

DEP-004 integration verified on 7 May with Identity / Privacy and Engineering. The customer profile service owns eligible service-notification preferences; the Nova application does not create an independent authoritative consent store. The approved channel and service eligibility model applies. Mandatory communications outside the configurable service-notification categories are unaffected.

| Control | Acceptance evidence (E-031) |
|---|---|
| Access | Authenticated user can read and change only their own eligible service preferences; unauthorized requests denied |
| Preference update | Authoritative profile service confirms committed preference before UI displays success; repeated update is idempotent |
| Freshness | Version-aware updates prevent silent overwrite; stale edit prompts refresh and reconfirmation |
| Failure | Missing, unavailable or unverified eligible consent results in no optional notification authorization; UI exposes safe unavailable/retry state |
| Audit | Preference change records include identity reference, category, channel, resulting state, version and timestamp; sensitive payloads excluded from application logs |
| Privacy | Opt-out respected; no default opt-in through error recovery; security/privacy checks passed |

18/18 preference contract and integration acceptance scenarios passed. Interface, error and version handling verified in pre-production. Customer-facing R3 flags remain disabled. DEP-004 verified for the preference capability; dispatch-side enforcement is part of DEP-003.

## 2. Dispatch contract and remaining integration (DEP-003)

NOVA-018 (order exception notification) and NOVA-019 (return/refund progress notification) remain S10 forecast candidates.

| Required evidence before completion | Owner |
|---|---|
| Validate event identity and schema version; safely reject unsupported version | Notification Platform / Engineering |
| Verify deduplication against stable event + recipient + approved channel identity; handle retry without creating new dispatch identity | Notification Platform / Engineering |
| Recheck authoritative consent before optional dispatch, including a preference change after event creation | Identity / Privacy / Engineering |
| Verify controlled retry, dead-letter handling, replay, traceability and failure alerts | Engineering / Operations |
| Confirm telemetry and applicable security/privacy/quality checks | Analytics / QE / Privacy |

Contract design agreed on 24 April; integrated verification remains pending. Additional specialist support estimate for S10 is ₹0.85 lakh above original S10 plan, replacing the previous ₹0.25 lakh estimate. No delivery or production outcome is assumed. PO retains notification scope within DEC-007; authorization of exposure remains with Enterprise Release / Change Governance.

## 3. Accessibility hardening (NOVA-026)

E-032 covers 24 additional accessibility regression scenarios across the already supported order, returns, refund and preference interfaces. Coverage includes keyboard navigation, focus restoration, screen-reader labels and status announcements, error identification, contrast and supported mobile layout.

DEF-008: keyboard focus was not restored following closure of contextual controls; corrected and retested on 6 May. At cut-off, 24/24 additional scenarios and 48/48 existing automated critical-journey regression scenarios pass (E-033), with zero open recorded test defects. Results apply to the tested scope and environments and are not a certification of full accessibility conformance.

Mandatory baseline accessibility was previously retained for R1/R2. These additions harden the Increment; no mandatory quality control was deferred. R3 features and new code changes remain subject to production readiness and authorization.

## 4. Integration and release follow-up

- NOVA-022 and NOVA-026 meet the applicable Definition of Done and contribute 10 SP to R3's 38 SP target.
- S10 integration evidence required for NOVA-018/019; optional notification dispatch remains disabled.
- Product KPI for proactive notification engagement cannot be reported until authorized exposure and a defined measurement cohort exist.
- No change to delivery horizon, authorized investment or prior post-horizon candidate deferrals.

[S9 delivery review](../03-Delivery-Management/Sprint-9-Delivery-and-Investment-Review.md) · [S9 execution evidence](../03-Delivery-Management/Sprint-9-Execution-R2-Stabilization-and-R3-Forecast.xlsx) · [DEC-007 R3 scope decision](./R3-Scope-Prioritization-and-Forecast.md) · [R2 stability acceptance](../04-Release-Management/R2-Stabilization-Exit.md)
