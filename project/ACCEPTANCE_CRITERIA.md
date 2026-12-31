# Acceptance criteria — General Insurance Claims Performance

## Data readiness (mandatory)
Open every approved input and inspect ≥5 rows/cells; confirm exact schema, period and grain, correct source and reuse terms, source size/hash, download date, row counts and scope. Save evidence in D1. If download fails, use documented equivalent route or obtain Mettelo approval; no made-up rows or alternate dataset. Pending source packs must not be marked ready.

## Scenario-specific validation

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | All records product aggregate (not firm level), unique product/category/year; no overlapping All and add-on categories treated as additive. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T2 | Acceptance and complaints represented as 0–1 where published; percentage-point changes=(new−old)×100; cost/premium can exceed 1, frequency interpreted per metadata. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T3 | Suppressed, intervals, blanks and incomparable labels remain null and logged; no mean of firm rates; use comparable product-category level only. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T4 | Five source cells across years, checks for both pp metrics within 0.01 pp (or source rounding); candidate adverse signal count and order reproducible. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T5 | Recommended products supported by valid comparison, context and next evidence; no determination of fair value or consumer guidance. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |

## Sign-off gates
| Gate | Pass condition |
|---|---|
| A1 | D1 actual approved data opened and provenance complete; Q1–Q5 and scope recorded. |
| A2 | D2 same results when rerun from approved inputs; correct grain, filters, missing values and exclusions; no hidden manual steps. |
| A3 | D3 CSV header/order, row coverage and calculations meet [deliverables](DELIVERABLES.md), including `outputs/comparability_log.csv`, `outputs/governance_priority.csv`; report quantitatively answers all Q1–Q5. |
| A4 | All three charts labelled with units, dates, cohort and source; figures trace to summary; T1–T5 executed, five source checks recorded; no unresolved material discrepancy. |
| A5 | D5 follows the decision rule below with evidence, comparator, practical owner/timeframe/KPI and limitations. |
| A6 | D6 repository is the participant's assigned delivery repository under Mettelo, reviewer has access; tag and SHA match, contributions/attribution complete; no prohibited data committed. |

## Decision rule
Create a candidate list of matched product/category groups where acceptance fell or complaints rose (numeric comparable observations). Rank by number of adverse signals (0–2), then largest acceptance decline and complaints increase; report missing indicators separately. Choose up to three, show frequency/payout and claims-cost context where published. If fewer than three comparable adverse cases, report fewer or justified monitoring-only candidates.

Material gate or test failure blocks sign-off. Unknown, unavailable, suppressed or excluded values must be stated; a BLOCKED test is not a pass. No marks for fictional findings.