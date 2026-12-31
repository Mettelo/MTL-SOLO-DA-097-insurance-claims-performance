# Download and prepare the data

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


## Step by step
1. Open the official link in a browser. If a JSON response displays as text, Ctrl+S (Windows) or Cmd+S (Mac); ensure extension is .json, not .html. If CSV is displayed, save as .csv. For XLSX or ZIP save downloaded file rather than its web preview. Rename to the local filename above where appropriate.
2. If ZIP, extract the stated CSV; if XLSX, open the relevant table and consult notes, not all worksheets. 
3. Put the required input in `data/raw/` and check the file isn't an HTML error page. 
4. From repo root optionally run `python scripts/check_inputs.py`; follow errors. Where manual fallback is used, record the equivalent source and adjust read instructions, rather than claiming the checker passed unchanged.
5. Complete `data/source_manifest.csv` with actual retrieval and source version. Use an immutable copy for analysis; note any revised vintage.
6. If both official routes fail, request the exact data pack from Mettelo and provide project ID and error; do not invent data or use a non-equivalent mirror.


