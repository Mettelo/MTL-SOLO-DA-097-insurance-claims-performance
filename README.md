# General Insurance Claims Performance

**Project:** MTL-SOLO-DA-097 · **Solo** · Insurance · claims / risk analyst · **Level:** beginner–intermediate · **Estimated effort:** 6–9 hours

## 1. The case study

You are the analyst commissioned by the **Product Governance Manager**. An insurance governance manager needs to identify general insurance products whose claim outcomes deserve investigation, using published market-level value measures instead of unreliable firm league tables.

**Business decision:** Select three product-level review priorities and explain what further evidence is required.

This is a simulated business commission using real public data, not a claim of work commissioned by the data publisher. One participant owns all stages; no team, paid cloud service or advanced machine learning is required.

**Scope:** FCA 2025 value measures workbook, aggregate product-level data; 2024 vs 2025 where comparable, no firm rankings or consumer advice.

## 2. Get the data first

## Exact input files

| Local filename | Official source |
|---|---|
| `fca_gi_value_measures_2025.xlsx` | [Open/download](https://www.fca.org.uk/publication/data/gi-value-measures-data-2025.xlsx) |

**Publisher page:** [Source and documentation](https://www.fca.org.uk/data/general-insurance-value-measures-data-2025)

**Fallback:** [Publisher or documented alternative](https://www.fca.org.uk/data/general-insurance-value-measures-data)

**Expected size/scope:** One XLSX, aggregate product worksheet only; no large claims-level records.

Open direct XLSX, or publication page > Download GI value measures 2025 (XLSX). Open workbook and locate aggregate product data (not firm-level); read metric definitions and suppression notes. 2024 values may be included; if absent use separately linked 2024 workbook, matching exact product and distribution category definitions.

**Required data fields:** product, distribution/add-on/stand-alone category as published, year, claims frequency, claims acceptance rate, average claims payout GBP, claims complaints as % of claims, claims costs as % of premiums when published.

**Licence and attribution:** FCA published numeric data; cite FCA, publication and legal terms https://www.fca.org.uk/legal; preserve source attribution, do not redistribute third-party content or FCA logos; link original if rights unclear.

**Data readiness (31 December 2026):** SOURCE ROUTE IDENTIFIED — original payload has not been downloaded or opened in this workspace. Before participant release, Mettelo should validate the download/import and optionally upload a fixed source pack.


Read [download guide](data/DOWNLOAD_GUIDE.md) and [data access verification](data/ACCESS_VERIFICATION.md) before importing. If the file is unavailable, follow the fallback above and contact Mettelo only if both routes fail; do not invent the dataset. Raw data goes in `data/raw/`. 

## 3. Questions to answer

Q1 — Which comparable products saw acceptance fall?

Q2 — Where are complaint rates high or worsening?

Q3 — What do payouts and claim frequency add?

Q4 — Which metrics are suppressed or non-comparable?

Q5 — Which products should governance review?

## 4. How to complete the project

1. Use market/product aggregate sheet; retain source labels and convert percentages consistently; treat suppressed/blank/range values as unavailable, not zero.
2. Match products and distribution categories across years; exclude duplicate totals and dissimilar categories from comparison.
3. Calculate changes in acceptance and complaints in percentage points; use source aggregate metrics directly, not unweighted means across firms.
4. Identify review candidates with worsening acceptance or higher complaints relative to comparable products; note payout, claims frequency and ratio context.
5. Provide three triage priorities and further evidence needed (mix, volumes, claims handling); avoid fair-value/legal conclusions from a single measure.

**Illustrative calculation (fictional numbers):** Acceptance 92% to 88% = −4 percentage points; not −4% relative change.

Recommended tools: Excel/LibreOffice for small CSVs, Power Query for JSON and workbooks, or Python/pandas or SQL. Choose one reproducible workflow; Power BI is optional for visuals, not a requirement.

## 5. Deliverables

| ID | Deliverable and exact submission location | Minimum acceptance |
|---|---|---|
| D1 | `docs/01-discovery/analysis_plan.md` + completed `data/source_manifest.csv` | Decision, Q1–Q5, scope, source URLs, actual download date and version, row counts, exclusions and data limitations. |
| D2 | `analysis/analysis.xlsx`, `analysis/analysis.ipynb` or `analysis/analysis.sql` plus import/run instructions; `data/processed/clean_data.csv` | Repeatable source-to-clean-to-output workflow; cleaned grain: one published aggregate product/category × year; fields as specified below. |
| D3 | `outputs/summary.csv` + `outputs/report.pdf` (or `report.md`) + editable analysis file | All Q1–Q5 answered with correct values, counts, denominators; three relevant visuals: Acceptance vs complaints scatter, year-on-year acceptance change, payout comparison. |
| D4 | `docs/03-validation/test_results.csv` + `outputs/quality_log.csv` | T1–T5 passed or exception justified; at least five traced source checks; corrections/exclusions logged. |
| D5 | `outputs/recommendations.md` | 2–3 decision-ready actions, each with evidence, owner, timeframe, follow-up KPI and limitation. |
| D6 | `submission/FINAL_SUBMISSION.md` | Link to own repo/workspace; run instructions, file links, source credit and self-assessment; no raw restricted files. |

Clean CSV columns: `product,distribution_category,year,claims_frequency,acceptance_rate,average_payout_gbp,complaints_rate,claims_cost_premium_ratio,coverage_note`.

Summary CSV columns: `product,distribution_category,acceptance_2024,acceptance_2025,acceptance_change_pp,complaints_2025,complaints_change_pp,avg_payout_2025,claims_cost_premium_ratio_2025,review_reason`.

Quality log columns: `check_id,issue,affected_rows,action,evidence`.


## 6. Acceptance and success

T1 — Unique product/category/year; no firm-level data.

T2 — Percent stored as fraction consistently; claims cost/premium may exceed 100%, not automatically invalid.

T3 — No suppressed value treated as zero; comparability notes present.

T4 — Changes are percentage points not percentage changes; five spot checks.

T5 — No direct consumer rankings or legal conclusions.

Success means evidence is complete, traceable, repeatable and actionable. No target business improvement is assumed from historical data. Read [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [assessment rubric](project/ASSESSMENT_RUBRIC.md).

## 7. Where to work

- [Getting started](project/GETTING_STARTED.md) and [local build](project/LOCAL_BUILD_GUIDE.md)
- [Business context](project/BUSINESS_CONTEXT.md) and [project brief](project/PROJECT_BRIEF.md)
- [Data sources](data/DATA_SOURCES.md), [download guide](data/DOWNLOAD_GUIDE.md), [source register](data/SOURCE_REGISTER.md)
- [Deliverables](project/DELIVERABLES.md), [traceability](project/REQUIREMENTS_TRACEABILITY.md), [success metrics](project/SUCCESS_METRICS.md)
- [Analysis](analysis/README.md), [outputs](outputs/README.md), [tests](tests/README.md)

## 8. Submission

Use your own authorised workspace/repository; preserve the original Mettelo brief. Complete [submission guide](submission/SUBMISSION_GUIDE.md) and [final submission](submission/FINAL_SUBMISSION.md). Do not share private data, raw restricted files or credentials. Credit Mettelo as the project brief and the original publisher as data source.
