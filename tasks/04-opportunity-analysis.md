# Task 4 — What is worth improving at HarborHome

[Task 3 friction evidence](03-friction-analysis.md) · [Formula workbook](../calculations/HarborHome_Analysis.xlsx), **Opportunity scenarios** and **Provider capacity**.

| Opportunity | Who benefits | Evidence and likely value | Constraint or uncertainty | Rank |
| --- | --- | --- | --- | ---: |
| Help plumbing residents find a time that meets their need, from quote shown to time selected. | Residents with urgent jobs, plumbers with suitable availability, HarborHome. | The largest service-level transition loss was 149 of 371 quotes (40.16%). One resident went elsewhere because the only slot was three days away (`U01`). Base scenario: 14.70 additional paid jobs and CAD 409.72 in potential four-week gross contribution uplift. | A small discovery effort can check actual slot availability against residents’ needs. Most reported spare plumbing slots are weekday mornings, which may have little value to urgent or evening requests. The share lost to unavailable times is unknown (`P01`, `F10`). | 1 |
| Help electrical residents who have confirmed get a provider commitment for a feasible time and job scope. | Residents with deadlines, electricians, support staff, HarborHome. | 34 of 182 confirmed requests (18.68%) lacked acceptance. A Saturday request ended in cancellation when Monday was offered (`U04`); provider and staff accounts describe calendar, parts and reassignment friction (`U09`, `S03`, `S04`). Base scenario: 4.41 additional paid jobs and CAD 162.63 in potential four-week gross contribution uplift. | Residents have already confirmed, and contribution per additional job is higher than plumbing. Matching existing providers to both the request time and required parts may be difficult. A small inquiry into unaccepted requests is feasible. Reassignment minutes are logged inconsistently (`P02`, `S03`). | 2 |
| Help plumbing residents submit usable job details so they can get a quote. | Residents unsure what to submit, plumbers who need usable details, HarborHome. | 56 of 427 requests (13.11%) did not progress from details to quote. One resident left when they could not identify which part of the pipe to photograph (`U02`). Better information could help residents reach a quote and reduce clarification. | It is feasible to observe where residents get stuck. The evidence for this specific early mechanism is narrower, recovered requests still face the scheduling and acceptance stages, and added contribution is unquantified. Improvement here may feed into the same plumbing capacity as rank 1 (`F06`, `U08`, `P01`). | 3 |

## Four-week scenarios

The period is the observed 2–29 November 2026 cohort, used as a monthly proxy (`F08`). Scenario results are expected values, so job counts can be fractional. Uplift uses unrounded values.

| Opportunity | Scenario | Observed loss | Assumed recovery | Recovered requests | Observed downstream rate | Jobs before capacity cap | Reported four-week capacity | Assumed usable capacity | Capped additional jobs | Potential monthly gross contribution uplift (CAD) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Plumbing time selection | Low | 149 | 5% | 7.45 | 65.77% | 4.90 | 32 | 8 | 4.90 | 136.57 |
| Plumbing time selection | Base | 149 | 15% | 22.35 | 65.77% | 14.70 | 32 | 16 | 14.70 | 409.72 |
| Plumbing time selection | High | 149 | 35% | 52.15 | 65.77% | 34.30 | 32 | 24 | 24.00 | 668.99 |
| Electrical provider acceptance | Low | 34 | 5% | 1.70 | 86.49% | 1.47 | 16 | 4 | 1.47 | 54.21 |
| Electrical provider acceptance | Base | 34 | 15% | 5.10 | 86.49% | 4.41 | 16 | 8 | 4.41 | 162.63 |
| Electrical provider acceptance | High | 34 | 35% | 11.90 | 86.49% | 10.29 | 16 | 12 | 10.29 | 379.47 |

| Service | Downstream basis | Weekly capacity × 4 | Weighted completed price | Commission | Variable cost/job | Contribution/additional job |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Plumbing | 146 paid ÷ 222 time selected | 8 × 4 = 32 (`P01`) | CAD 182.64 | 18% | CAD 5 | CAD 27.87 |
| Electrical | 128 paid ÷ 148 provider accepted | 4 × 4 = 16 (`P02`) | CAD 232.62 | 18% | CAD 5 | CAD 36.87 |

- **Recovery.** The 5%, 15% and 35% inputs are unvalidated sensitivity assumptions for each loss pool. Low represents a small subset with a solvable barrier, base assumes some recurring cases are solvable, and high tests what happens if a substantial minority can be moved to the next stage. Using the same inputs makes the comparison transparent. The stories describe specific barriers and supply no measured recovery rate (`F11`; Field guide `A11:B11`).
- **Downstream.** Recovered requests enter at Time selected for plumbing or Provider accepted for electrical. The model applies each service’s observed rate from that stage to Completed & paid and uses its historical completed-job price mix. Recovered cases may differ in urgency, complexity or price (`F09`; Journey counts `F2:I13`; Field guide `A5:B9`).
- **Capacity.** The model caps completions at 25%, 50% or 75% of each service’s reported four-week capacity to test poor, partial and favorable matching. Those shares are also unvalidated. Plumbing slots are mostly weekday mornings, and evening work needs notice. Electrical matches depend on time and job requirements, including specialist parts. Compatible capacity could be zero, and services cannot borrow each other’s capacity (`F10`, `S04`, `P01`, `P02`, `U01`, `U04`, `U09`).
- **Contribution.** Capped completions × (weighted price × commission − per-job variable cost). Historical advertising is already incurred. Uplift excludes it and unknown implementation, added operating and manual rework costs. Each opportunity is evaluated on its own. There is no combined estimate (`F02`, `F03`, `F04`).

## Recommendation

Investigate whether plumbing residents who receive a quote can find a time that meets their needs. This was the largest service-level transition loss, with 149 of 371 requests stopping there, and one resident went elsewhere because the offered time was too late (`U01`). The base scenario yields about 15 additional paid jobs and CAD 410 in potential four-week gross contribution. Use the single discovery experiment to compare resident reasons for stopping with actual provider slots and job fit. Electrical acceptance has stronger evidence about provider checks but a smaller modeled base uplift and parts constraints. Plumbing photo clarification has narrower evidence and leaves the scheduling barrier in place. Defer the CEO’s AI assistant until the barrier is verified. If time mismatch explains few losses or compatible plumbing capacity is scarce, reconsider electrical acceptance. (`F07`, `P01`, `P02`, `S01`)

**Word count** — 132 (excludes evidence citations).
