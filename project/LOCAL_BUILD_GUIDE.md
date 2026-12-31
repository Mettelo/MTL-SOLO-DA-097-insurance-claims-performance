# Local build guide

## Choose your workflow

- Excel: Data > Get Data > From Text/CSV, JSON or Workbook. For semicolon CSV set delimiter; for JSON expand list/record in Power Query. Save original data separately and add calculated columns/pivots on new sheets. LibreOffice works for CSV; use Python to flatten JSON if needed.
- Python: install Python 3, then optionally `python -m pip install pandas openpyxl matplotlib`. Place your notebook/script in analysis/ and use relative paths. Export CSV with headers and without row index. No cloud credential needed.
- SQL: import a clean CSV into a local engine (DuckDB/SQLite); retain import steps, SQL file and exported results.

## Exact project workflow
1. Use market/product aggregate sheet; retain source labels and convert percentages consistently; treat suppressed/blank/range values as unavailable, not zero.
2. Match products and distribution categories across years; exclude duplicate totals and dissimilar categories from comparison.
3. Calculate changes in acceptance and complaints in percentage points; use source aggregate metrics directly, not unweighted means across firms.
4. Identify review candidates with worsening acceptance or higher complaints relative to comparable products; note payout, claims frequency and ratio context.
5. Provide three triage priorities and further evidence needed (mix, volumes, claims handling); avoid fair-value/legal conclusions from a single measure.



**Expected cleaned grain:** one published aggregate product/category × year. **Columns:** `product,distribution_category,year,claims_frequency,acceptance_rate,average_payout_gbp,complaints_rate,claims_cost_premium_ratio,coverage_note`. Save to `data/processed/clean_data.csv`.

**Output columns:** `product,distribution_category,acceptance_2024,acceptance_2025,acceptance_change_pp,complaints_2025,complaints_change_pp,avg_payout_2025,claims_cost_premium_ratio_2025,review_reason`. Save to `outputs/summary.csv`.

**Worked example — not source data:** Acceptance 92% to 88% = −4 percentage points; not −4% relative change.

Use source documentation for definitions. Do not quietly drop rows: record exclusions and reasons. Avoid putting raw external data into your public repository unless redistribution is permitted.
