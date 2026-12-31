# General Insurance Claims Performance

**Project:** MTL-SOLO-DA-097 · **Solo** · Insurance · claims / risk analyst · **Level:** beginner–intermediate · **Estimated effort:** 6–9 hours

## 1. The problem you will solve
You are a solo analyst reporting to the **Product Governance Manager** in a simulated commission using real published data.

A product governance manager can review three UK general-insurance product groups. Headline claim acceptance is not sufficient: product mix, complaints, payouts and reporting coverage affect interpretation. Build a comparable market-level 2024/2025 triage list rather than ranking individual insurers or advising customers.

**Decision and success outcome:** Create a candidate list of matched product/category groups where acceptance fell or complaints rose (numeric comparable observations). Rank by number of adverse signals (0–2), then largest acceptance decline and complaints increase; report missing indicators separately. Choose up to three, show frequency/payout and claims-cost context where published. If fewer than three comparable adverse cases, report fewer or justified monitoring-only candidates.

**Scope:** FCA 2025 value measures workbook, aggregate product-level data; 2024 vs 2025 where comparable, no firm rankings or consumer advice.

## 2. Get your data before analysis


## Exact input files

| Local filename | Official source |
|---|---|
| `fca_gi_value_measures_2025.xlsx` | [Open/download](https://www.fca.org.uk/publication/data/gi-value-measures-data-2025.xlsx) |
| `fca_gi_value_measures_2024.xlsx` | [Open/download](https://www.fca.org.uk/publication/data/gi-value-measures-data-2024.xlsx) |

**Publisher page:** [Source and documentation](https://www.fca.org.uk/data/general-insurance-value-measures-data-2025)

**Fallback:** [Publisher or documented alternative](https://www.fca.org.uk/data/general-insurance-value-measures-data)

**Expected size/scope:** Two XLSX releases (2024 and 2025), aggregate product worksheets only; no large claims-level records.

Download both direct XLSX files, or publication page > Download GI value measures 2025 (XLSX). Open workbook and locate aggregate product data (not firm-level); read metric definitions and suppression notes. 2024 values may be included; if absent use the [2024 publication](https://www.fca.org.uk/data/general-insurance-value-measures-data-2024) and its workbook, matching exact product and distribution category definitions.

**Required data fields:** product, distribution/add-on/stand-alone category as published, year, claims frequency, claims acceptance rate, average claims payout GBP, claims complaints as % of claims, claims costs as % of premiums when published.

**Licence and attribution:** FCA published numeric data; cite FCA, publication and legal terms https://www.fca.org.uk/legal; preserve source attribution, do not redistribute third-party content or FCA logos; link original if rights unclear.

**Data readiness (31 December 2026):** SOURCE ROUTE IDENTIFIED — original payload has not been downloaded or opened in this workspace. Before participant release, Mettelo should validate the download/import and optionally upload a fixed source pack.




Follow [exact download and access guide](data/DOWNLOAD_GUIDE.md) and [data access verification](data/ACCESS_VERIFICATION.md). Open approved files, inspect five source rows/cells, record provenance and source fields, then start analysis. Do not use an unapproved substitute. 

## 3. Business questions
Q1. Which matched product categories saw acceptance fall and by how many pp?

Q2. Which categories show high or increasing complaint rates?

Q3. How do frequency and payout contextualise priority groups?

Q4. Which suppressed, range or unmatched data limit a comparison?

Q5. Which three groups merit governance review and what information should be requested?

## 4. How to complete it
1. Download both official workbooks. In Excel inspect worksheet names and metric definition; select product-level aggregate, not firm-level sheet. Preserve labels, distinguish All vs stand-alone vs add-on; never sum overlapping categories.
2. Use same-year source published data; if latest release explicitly restates 2024 use that and document instead of mixing revisions. Convert percentages stored as text by dividing number by 100; numeric Excel percentage cells are already fractions.
3. Join exact product/category across years, document non-comparable or renamed labels. Create pp differences and adverse flags; missing metrics do not count as favourable or adverse. Compare using published aggregates only.

Illustrative example (fictional numbers): Acceptance 92% to 88% = −4 percentage points; not −4% relative change.

Tools: Excel/Power Query, Python or SQL; one reproducible approach is sufficient. Power BI optional. [Detailed analysis/output specification](project/ANALYSIS_SPECIFICATION.md) and [local build guide](project/LOCAL_BUILD_GUIDE.md).

## 5. Deliverables
| ID | Required files | Specific acceptance evidence |
|---|---|---|
| D1 | `docs/01-discovery/requirements.md`, `data/metadata/SOURCE_MANIFEST.md`, `data/source_manifest.csv` | Stakeholder, decision, Q1–Q5, scope/field mapping; filenames, source/version, retrieval date, size/hash, row counts, five source checks and licence/portal access. |
| D2 | Editable `analysis/analysis.xlsx`, `analysis/analysis.ipynb` or `analysis/analysis.sql`; `data/processed/clean_data.csv`; `docs/02-implementation/method_log.md` | Reproducible from approved source, grain one published aggregate product/category × year; all filters/formulas/exclusion logic documented. |
| D3 | `outputs/summary.csv`, `outputs/comparability_log.csv`, `outputs/governance_priority.csv`, `outputs/data_quality.csv`, `outputs/quality_log.csv`, `outputs/report.pdf` or `outputs/report.md` | Exactly specified headers/rows and all five questions answered quantitatively. Three required visuals (below) and source/period/units/denominators labelled. |
| D4 | `docs/03-validation/test_results.csv`, `docs/03-validation/source_spot_checks.csv` | T1–T5 expected, actual, evidence, pass/fail/blocked and disposition; ≥5 independent checks, no unresolved material issue. |
| D5 | `docs/04-handover/recommendation.md` | Apply stated prioritisation rule; actual value, comparator, linked evidence, owner, next step, due date or timeframe, follow-up metric and limitation for each proposed review. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Assigned delivery repository under Mettelo, exact final commit SHA/tag, artifact links, source/AI disclosure and repeatability instructions. |

### Exact CSV outputs

| Path | Columns in order | Grain/required coverage |
|---|---|---|
| `data/processed/clean_data.csv` | `product,distribution_category,year,claims_frequency,acceptance_rate,average_payout_gbp,complaints_rate,claims_cost_premium_ratio,coverage_note` | one published aggregate product/category × year |
| `outputs/summary.csv` | `product,distribution_category,acceptance_2024,acceptance_2025,acceptance_change_pp,complaints_2024,complaints_2025,complaints_change_pp,claims_frequency_2025,avg_payout_2025,claims_cost_premium_ratio_2025,adverse_signal_count,review_reason` | one row per matched comparable product/category, null unavailable metrics |
| `outputs/comparability_log.csv` | `product,distribution_category,year,metric,source_value,issue,treatment` | Every suppressed, range, noncomparable, unmatched or renamed product/metric used or excluded. |
| `outputs/governance_priority.csv` | `product,distribution_category,review_rank,adverse_signal_count,acceptance_change_pp,complaints_change_pp,payout_context,coverage_note,evidence_request` | Up to three priorities or documented monitoring-only candidates. |
| `outputs/data_quality.csv` | `check_id,input_count,retained_count,excluded_count,missing_count,reason,unit` | One row per meaningful filter or quality check; don't add overlapping counts. |
| `outputs/quality_log.csv` | `check_id,issue,affected_rows,action,evidence` | One row per material issue or empty header if none. |
| `docs/03-validation/source_spot_checks.csv` | `check_id,source_file,source_locator,metric,expected,actual,status,evidence` | At least five independent checks. |

Use blank CSV cells for not available, not zero. Record units: percentages as proportions unless header says pct/pp; `*_pp` is percentage-point number, `*_pct` is percentage number. Do not round before calculation; display in suitable units, with rounding noted.

### Decision pack
- One-page decision summary, followed by methods, data quality and limitations (2–4 pages total or equivalent Markdown).
- Chart 1: Matched product claims acceptance change (pp).
- Chart 2: 2025 acceptance vs claims complaint rate (labels and coverage note).
- Chart 3: Average payout/context for review candidates (GBP; unavailable labelled).
- Each conclusion links to a relevant table/chart and numerical result, with scope/denominator.
- Provide editable source, not screenshot-only. Supporting tables must be exports of the analysis or traceable calculations.

## 6. Acceptance criteria
- T1: All records product aggregate (not firm level), unique product/category/year; no overlapping All and add-on categories treated as additive.
- T2: Acceptance and complaints represented as 0–1 where published; percentage-point changes=(new−old)×100; cost/premium can exceed 1, frequency interpreted per metadata.
- T3: Suppressed, intervals, blanks and incomparable labels remain null and logged; no mean of firm rates; use comparable product-category level only.
- T4: Five source cells across years, checks for both pp metrics within 0.01 pp (or source rounding); candidate adverse signal count and order reproducible.
- T5: Recommended products supported by valid comparison, context and next evidence; no determination of fair value or consumer guidance.

Use [full acceptance criteria](project/ACCEPTANCE_CRITERIA.md), [assessment rubric](project/ASSESSMENT_RUBRIC.md) and validation log. Data ready, all D1–D6, correct checks, traceability and own Mettelo delivery repository are mandatory. Material errors block sign-off.

## 7. Submit your work
Create/use your assigned **private repository under the Mettelo GitHub organisation** (recommended naming pattern `MTL-SOLO-DA-097-<github-username>`, unless assigned another name). Never commit your solution to this master challenge. Accept invitation, select owner Mettelo, upload authored files, commit and tag `v1.0-mettelo-submission`. If organisation permission is missing, request provisioning. Submit exact URL, tag and final SHA using the designated Mettelo submission channel. Full [submission guide](submission/SUBMISSION_GUIDE.md) and [final submission template](submission/FINAL_SUBMISSION.md).

## 8. Project navigation
[Getting started](project/GETTING_STARTED.md) · [Project brief](project/PROJECT_BRIEF.md) · [Data download](data/DOWNLOAD_GUIDE.md) · [Analysis specification](project/ANALYSIS_SPECIFICATION.md) · [Deliverables](project/DELIVERABLES.md) · [Acceptance](project/ACCEPTANCE_CRITERIA.md) · [Submission](submission/SUBMISSION_GUIDE.md)
