# Project brief — General Insurance Claims Performance

## Commission and problem
**Your role:** Insurance · claims / risk analyst. You are the solo analyst reporting to the **Product Governance Manager** in a simulated commission using authentic published data.

A product governance manager can review three UK general-insurance product groups. Headline claim acceptance is not sufficient: product mix, complaints, payouts and reporting coverage affect interpretation. Build a comparable market-level 2024/2025 triage list rather than ranking individual insurers or advising customers.

## Decision and outcome
Create a candidate list of matched product/category groups where acceptance fell or complaints rose (numeric comparable observations). Rank by number of adverse signals (0–2), then largest acceptance decline and complaints increase; report missing indicators separately. Choose up to three, show frequency/payout and claims-cost context where published. If fewer than three comparable adverse cases, report fewer or justified monitoring-only candidates.

## In scope
FCA 2025 value measures workbook, aggregate product-level data; 2024 vs 2025 where comparable, no firm rankings or consumer advice.

Out of scope: work requiring team members, paid services or production infrastructure, unapproved data substitution, fabricated outcomes, and unsupported causal or individual-level conclusions. The dataset represents the specified published source, not a real engagement with its publisher.

## Required business questions
Q1. Which matched product categories saw acceptance fall and by how many pp?

Q2. Which categories show high or increasing complaint rates?

Q3. How do frequency and payout contextualise priority groups?

Q4. Which suppressed, range or unmatched data limit a comparison?

Q5. Which three groups merit governance review and what information should be requested?

## How to work
1. Download both official workbooks. In Excel inspect worksheet names and metric definition; select product-level aggregate, not firm-level sheet. Preserve labels, distinguish All vs stand-alone vs add-on; never sum overlapping categories.
2. Use same-year source published data; if latest release explicitly restates 2024 use that and document instead of mixing revisions. Convert percentages stored as text by dividing number by 100; numeric Excel percentage cells are already fractions.
3. Join exact product/category across years, document non-comparable or renamed labels. Create pp differences and adverse flags; missing metrics do not count as favourable or adverse. Compare using published aggregates only.

See [calculation and output specification](ANALYSIS_SPECIFICATION.md), [deliverables](DELIVERABLES.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md) and [data download guide](../data/DOWNLOAD_GUIDE.md).
