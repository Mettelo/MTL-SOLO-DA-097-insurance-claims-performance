# Analysis specification — General Insurance Claims Performance

## Decision
Create a candidate list of matched product/category groups where acceptance fell or complaints rose (numeric comparable observations). Rank by number of adverse signals (0–2), then largest acceptance decline and complaints increase; report missing indicators separately. Choose up to three, show frequency/payout and claims-cost context where published. If fewer than three comparable adverse cases, report fewer or justified monitoring-only candidates.

## Walkthrough
1. Download both official workbooks. In Excel inspect worksheet names and metric definition; select product-level aggregate, not firm-level sheet. Preserve labels, distinguish All vs stand-alone vs add-on; never sum overlapping categories.
2. Use same-year source published data; if latest release explicitly restates 2024 use that and document instead of mixing revisions. Convert percentages stored as text by dividing number by 100; numeric Excel percentage cells are already fractions.
3. Join exact product/category across years, document non-comparable or renamed labels. Create pp differences and adverse flags; missing metrics do not count as favourable or adverse. Compare using published aggregates only.

**Illustrative calculation (fictional):** Acceptance 92% to 88% = −4 percentage points; not −4% relative change.

## Output contract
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

## Questions
Q1. Which matched product categories saw acceptance fall and by how many pp?

Q2. Which categories show high or increasing complaint rates?

Q3. How do frequency and payout contextualise priority groups?

Q4. Which suppressed, range or unmatched data limit a comparison?

Q5. Which three groups merit governance review and what information should be requested?

## Validation
See [acceptance criteria](ACCEPTANCE_CRITERIA.md).