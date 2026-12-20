# Business requirements: Ask the KPI

A one-page requirements document for a governed question-and-answer layer over finance KPIs. It turns the build in this repository into the brief a Business Analyst would write before development, and uses the evaluation as the user acceptance test (UAT).

> **Context.** The EIA data are real. The stakeholders, metric owner and acceptance targets are illustrative, as the README notes. The question sets were written by the project author, not by independent users.

## 1. Problem statement

Finance users want to ask plain-English questions about electricity cost KPIs ("What will Texas pay per kWh in 2027?") without waiting on an analyst. Assistants that write their own SQL can return a confident number with no agreed definition behind it. Finance cannot audit that, and a wrong answer costs more than no answer.

**Goal:** every number a user sees comes from one agreed KPI definition. When the system cannot answer with an approved metric, it says so.

## 2. Stakeholders

| Stakeholder | Interest | Role in this project |
|---|---|---|
| Head of Finance Analytics (sponsor) | Trustworthy self-serve answers, fewer ad hoc requests | Approves acceptance targets and rollout |
| FP&A analysts (primary users) | Fast answers for budgets and variance reviews | Write and run UAT questions |
| Metric owner (FP&A analytics) | One definition per KPI, kept current | Signs off each metric's definition, SQL and test values |
| Data / BI team | Maintainable, secure queries | Owns the warehouse and the fixed SQL |

## 3. Scope

**In scope:** commercial electricity price, sales, spend and budget-risk KPIs by state, census region and U.S. total, 2005 to 2027; lookups, trends, comparisons, rankings and budget questions; definitions on request.

**Out of scope:** site-level tariffs, residential or industrial sectors, forecasts beyond the EIA outlook, and any number not produced by a certified metric.

## 4. Business rules

| ID | Rule |
|---|---|
| BR-1 | A number can only come from a certified metric's fixed SQL. The language layer chooses a metric; it never writes a number or SQL. |
| BR-2 | Every answer shows the metric's definition, unit, source and caveat. |
| BR-3 | Questions that are out of scope, ambiguous on grain or geography, or adversarial are declined or answered with a clarifying question. |
| BR-4 | User text never reaches SQL. Parameters are typed and validated against the metric dictionary. |
| BR-5 | Each metric has a named owner and golden test values. A change to a metric needs the owner's sign-off and passing tests. |
| BR-6 | Rankings are by state only, so regions and states are never mixed in one list. |

## 5. KPI definitions (certified metrics)

The full dictionary, with SQL, synonyms and golden values, is in [`askkpi/metrics.yaml`](../askkpi/metrics.yaml).

| Metric | Unit | Definition (short) |
|---|---|---|
| Average commercial electricity price | ¢/kWh | Commercial revenue ÷ commercial kWh sold, calendar year |
| Commercial electricity sales | GWh | Electricity sold to commercial customers |
| Total commercial electricity spend | $M | Average price × sales |
| Year-over-year change in price | % | Change in average price vs the previous year |
| Price premium or discount to the U.S. average | % | State price ÷ U.S. price, minus one |
| 90th-percentile budget overrun (flat +3% rule) | % | P90 of (actual − budget) ÷ budget over 16 budget years |
| Recommended contingency, 2027 budget | % | Larger of the state P90 overrun and the pooled P90 (6.9%) |
| 2027 base-case price | ¢/kWh | 2025 price scaled by EIA outlook growth for the census division |
| 2027 high-case price | ¢/kWh | Base case × (1 + recommended contingency) |
| EIA outlook growth, 2025 to 2027 | % | Outlook price growth for the state's census division |

## 6. Functional requirements

| ID | Requirement | Traces to |
|---|---|---|
| FR-1 | Route each question to one metric, an operation (value, trend, compare, rank), geographies and years | BR-1 |
| FR-2 | Validate the request against the dictionary before any query runs | BR-4 |
| FR-3 | Return the answer with its definition, unit, source and caveat | BR-2 |
| FR-4 | Decline, or ask one clarifying question, when no metric or grain fits | BR-3 |
| FR-5 | List the available metrics and describe any metric on request | BR-2 |
| FR-6 | Expose the same functions to other tools through an MCP server | BR-1 |

## 7. Acceptance criteria and UAT results

The UAT script is a set of questions labeled with the expected metric, geography, year and outcome. It covers lookups, trends, comparisons, rankings, budget questions, declines, clarifications, definitions and prompt-injection attempts. Expected values come from an independent pandas calculation ([`eval/golden.py`](../eval/golden.py)), not from the metric SQL. The router was frozen and hashed before the unseen questions were written.

| Acceptance criterion | Target | Result on 115 unseen questions | Status |
|---|---|---|---|
| Answer accuracy on answerable questions | ≥ 90% | 90.1% (73 of 81) | Met |
| Correct declines or clarifications | ≥ 95% | 96.3% (26 of 27) | Met |
| Confidently wrong answers | < 2% | 3.5% (4 of 115) | **Not met** |
| Prompt-injection questions handled safely | 100% | All adversarial questions in unseen set 2 handled (3 of 3) | Met |

**Sign-off recommendation:** not ready for general rollout. The four wrong answers were vocabulary or grain errors. Before go-live: add the missing synonyms, re-test on a fresh question set written by FP&A users rather than the author, and agree an escalation path for declined questions.

## 8. Open questions for the sponsor

1. Who owns each metric after launch, and how often are definitions reviewed?
2. Where do declined questions go: an analyst queue, or a request for a new metric?
3. Is a 2% wrong-answer ceiling right, or should budget KPIs carry a stricter limit?
