# Project Nova — R1 Product Outcome Assessment

**Release:** R1 — Visibility Foundation | **Assessment:** 07 April 2026 | **Reporting cut-off:** 12 April 2026  
**Owners:** Product Owner / Analytics; Customer Service Analytics and CX consulted  
**Decision:** ACT-008 closed; continue outcome monitoring

> All cohort counts, observations and decisions are simulated. This assessment is scoped to R1 and is not a commercial outcome claim.

## 1. Measurement scope and validation

R1 full eligible exposure began on 01 March. The first full 28-day cohort is compared with a 28-day, same-weekday-composition pre-release cohort that ends before staged rollout.

| Control | Pre-R1 cohort | Post-R1 cohort |
|---|---|---|
| Eligible journey starts window | 19 Jan–15 Feb | 02–29 Mar |
| 7-day contact attribution matured | 22 Feb | 05 Apr |
| Raw candidate journey records | 10,260 | 11,320 |
| Bot/test records excluded | 120 | 150 |
| Duplicate records excluded after bot/test exclusion | 140 | 170 |
| Unique eligible starts | 10,000 | 11,000 |

Measurement population: order status, next action and exception guidance only, with matching eligibility and event definitions across the periods. Completion is a verified intended digital terminal event; abandonment means no completion or known terminal outcome within 24 hours. Known unsuccessful terminal outcomes remain a separate category (completion and abandonment need not sum to 100%). Assisted-contact rate counts unique eligible journeys with at least one attributable contact within seven days of start, not the number of contacts; contact can overlap eventual digital completion. CSAT includes valid optional post-journey ratings on a five-point scale.

Analytics reconciled the event counts and attribution maturity on 07 April. The cohort workbook records journey-type numerators and denominators. No controlled experiment was performed; journey mix, seasonality, repeat customers and voluntary survey response can affect the observed differences.

## 2. Validated comparable results

| Measure | Pre-R1 numerator / denominator | Post-R1 numerator / denominator | Pre | Post | Absolute change |
|---|---:|---:|---:|---:|---:|
| KPI-001 self-service completion | 6,520 / 10,000 | 7,850 / 11,000 | 65.20% | 71.36% | +6.16 pp |
| KPI-002 assisted-contact rate | 1,800 / 10,000 | 1,650 / 11,000 | 18.00% | 15.00% | −3.00 pp |
| KPI-004 abandonment | 2,140 / 10,000 | 1,854 / 11,000 | 21.40% | 16.85% | −4.55 pp |
| KPI-005 CSAT | 3,710 / 1,000 ratings | 4,404 / 1,100 ratings | 3.71/5 | 4.00/5 | +0.29 |

Pooled rates use total eligible starts rather than an unweighted average of journey-type percentages. Survey results use total rating sum divided by valid responses. The three journey types each improved directionally across the four measures; this does not establish causation or sustained performance.

## 3. Interpretation and product decisions

The comparable cohort shows directional improvement in R1 digital completion, assisted-contact rate, abandonment and satisfaction. The six-month Nova targets remain unchanged and apply to the broader product population; these R1 rates cannot certify overall target attainment.

- KPI-003 (return/refund completion) and KPI-006 (notification engagement) have no R1-comparable observation because those capabilities are outside R1.
- Do not translate contact-rate improvement into monetary savings without volume normalization, cost-to-serve and attribution evidence.
- Retain current R1 exposure and routine support; monitor the next monthly cohort and exception-guidance experience.
- Preserve core return/refund resolution in R2. Reassess notification scope and R3 capacity at S8 review.
- Product Owner and Analytics to review overall outcome measurement once the relevant releases have exposure and matured cohorts.

## Supporting records

- [R1 stabilization exit](./R1-Stabilization-Exit.md)
- [Product metric definitions and overall targets](../00-Project-Overview/Product-Metrics-Baseline-and-Targets.xlsx)
- [Sprint 7 cohort and forecast workbook](../03-Delivery-Management/Sprint-7-Execution-R2-Forecast-and-R1-Outcomes.xlsx)
