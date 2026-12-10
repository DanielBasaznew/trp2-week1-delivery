# Task 1 — HarborHome’s business model and performance

## 1.1 Business model

HarborHome is a two-sided Canadian marketplace. It helps residents find independent local plumbers, electricians and cleaners, get a quote and choose a time. It gives professionals access to household jobs they can accept. A resident confirms the request before the provider accepts. Staff try to reassign jobs a provider cannot accept. (`F01`, `F05`, `F06`; official assignment scenario)

The resident pays the listed price after completion → the provider receives 82% and HarborHome retains 18% as commission revenue. Uncompleted jobs earn HarborHome zero revenue. Each completed job costs HarborHome CAD 5 in payment processing and routine support. HarborHome also pays for advertising at campaign level. Extra manual rework is tracked separately. Staff salaries and fixed overhead are excluded from contribution. (`F02`, `F03`, `F04`, `S05`)

**Word count** — 112 (excludes evidence citations and table).

| Value driver | Who benefits | Measure | Why it matters |
| --- | --- | --- | --- |
| Turn more requests into completed jobs | Residents, providers, HarborHome | Completed jobs ÷ unique requests in the same cohort (%) | Residents get the work done, providers get paid and HarborHome earns commission. Management wants more completed jobs. (`F02`, `F09`, `S01`) |
| Match selected times to providers who can accept them | Residents, providers, support staff | Confirmed requests accepted by the first assigned provider for the original selected time ÷ confirmed requests (%) | A displayed time can be unavailable to a provider, and reassignment takes staff effort. (`F05`, `F06`, `S03`, `S04`) |
| Increase contribution per completed job | HarborHome | (Commission revenue − stated variable costs) ÷ completed jobs (CAD/job, before advertising) | Shows what an average job leaves to cover advertising and other expenses. (`F02`, `F03`, `F04`, `S05`) |

**Evidence and assumptions.** The business model uses the simulated rules in Business facts. Staff notes give stakeholder accounts. The three measures are proposed, with no targets implied. The first-provider measure assumes that request, assignment, selected-time and acceptance histories can be linked. Reassignment and follow-up minutes are logged inconsistently (`S03`), available extra capacity is self-reported (`F10`, `S04`), and the case has no causal experiment or actual customer survey (`F11`).

**Source wording.** `F01` summarizes HarborHome as a marketplace for household repairs. The assignment scenario explicitly includes home cleaning. The assignment and slides describe funding for an experiment in the current challenge, whereas `F07` says “next week.” Both specify one small discovery experiment, and the exact start date needs confirmation.

## 1.2 Business performance

[Formula workbook](../calculations/HarborHome_Analysis.xlsx), **Summary** and **Weekly** tabs. Covers the 2–29 November 2026 simulated request cohorts followed through 6 December (`F08`, `F09`). All monetary amounts are CAD.

| Service | Completed jobs | Customer payments | Weighted avg price | HarborHome revenue | Provider payouts | Variable costs | Recorded advertising | Contribution before ads | Contribution after ads |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Plumbing | 146 | 26,665.00 | 182.64 | 4,799.70 | 21,865.30 | 730.00 | 1,460.00 | 4,069.70 | 2,609.70 |
| Electrical | 128 | 29,775.00 | 232.62 | 5,359.50 | 24,415.50 | 640.00 | 1,060.00 | 4,719.50 | 3,659.50 |
| Cleaning | 355 | 38,190.00 | 107.58 | 6,874.20 | 31,315.80 | 1,775.00 | 1,660.00 | 5,099.20 | 3,439.20 |
| **Marketplace** | **629** | **94,630.00** | **150.45** | **17,033.40** | **77,596.60** | **3,145.00** | **4,180.00** | **13,888.40** | **9,708.40** |

**Formula basis.** Sum completed-and-paid jobs and the product of those jobs and the same row’s mean price. Divide payments by completed jobs for the weighted average. Apply the 18% commission and 82% payout to payments, and multiply completed jobs by CAD 5 for variable costs. Subtract variable costs from commission, then subtract recorded advertising for the after-ads result. See Journey counts `A2:K13` (plumbing rows 2, 5, 8, 11; electrical 3, 6, 9, 12; cleaning 4, 7, 10, 13), Field guide `A8:B10`, and `F02`–`F04`.

**Interpretation.** Cleaning had the most completions and highest contribution before advertising. Electrical led after recorded advertising, with CAD 3,659.50. The historical totals do not establish how many jobs ads generated. Contribution excludes extra manual rework, staff salaries and fixed overhead (`F03`, `F04`; Field guide, Missing information).

**Source check.** Journey counts `C2:C13` supports the growth lead’s request-volume observation (`S02`). Request volume alone does not establish where discovery should focus. The intro slide abbreviates the end of the flow as payment after service, and the Field guide defines the measured outcome as both completed and paid.
