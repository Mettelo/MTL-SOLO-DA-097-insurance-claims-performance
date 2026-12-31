# Data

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


Never edit the original files. Process a separate copy in data/processed. Record actual download date, source revision, row counts, SHA-256 where possible and any transformations in [source manifest](source_manifest.csv).
Additional prior-year workbook: [2024 FCA workbook](https://www.fca.org.uk/publication/data/gi-value-measures-data-2024.xlsx). Use the same approved source definitions and record actual vintage.
