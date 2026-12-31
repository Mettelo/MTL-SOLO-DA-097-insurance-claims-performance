# Local build guide

## Choose your workflow

- Excel: Data > Get Data > From Text/CSV, JSON or Workbook. For semicolon CSV set delimiter; for JSON expand list/record in Power Query. Save original data separately and add calculated columns/pivots on new sheets. LibreOffice works for CSV; use Python to flatten JSON if needed.
- Python: install Python 3, then optionally `python -m pip install pandas openpyxl matplotlib`. Place your notebook/script in analysis/ and use relative paths. Export CSV with headers and without row index. No cloud credential needed.
- SQL: import a clean CSV into a local engine (DuckDB/SQLite); retain import steps, SQL file and exported results.

## Exact project workflow
1. Download both official workbooks. In Excel inspect worksheet names and metric definition; select product-level aggregate, not firm-level sheet. Preserve labels, distinguish All vs stand-alone vs add-on; never sum overlapping categories.
2. Use same-year source published data; if latest release explicitly restates 2024 use that and document instead of mixing revisions. Convert percentages stored as text by dividing number by 100; numeric Excel percentage cells are already fractions.
3. Join exact product/category across years, document non-comparable or renamed labels. Create pp differences and adverse flags; missing metrics do not count as favourable or adverse. Compare using published aggregates only.

**Scope**: FCA 2025 value measures workbook, aggregate product-level data; 2024 vs 2025 where comparable, no firm rankings or consumer advice.

**Illustrative calculation:** Acceptance 92% to 88% = −4 percentage points; not −4% relative change.

**Output contract:** [analysis specification](ANALYSIS_SPECIFICATION.md) and [deliverables](DELIVERABLES.md). Export exact required CSVs, not just screenshots. Record excluded rows, preserve source and rerun workflow.