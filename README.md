# General Insurance Claims Performance

**Project:** MTL-SOLO-DA-097 · **Solo project**  
**Career focus:** Insurance analyst / claims analyst · **Stakeholder:** Product Governance Manager

## Business context and problem statement

A general-insurance governance team is reviewing product-level claims performance. It has market statistics but no comparative summary of acceptance rates, complaints, claims frequency and payouts across two reporting years. A decline in claims acceptance could justify investigation, but product mix and reporting suppression mean that headline comparisons alone are insufficient.

## Your assignment

Identify up to three comparable UK general-insurance product categories that warrant further claims governance investigation, using the published FCA market-level value measures. Explain which observed signals justify review and what additional evidence would be necessary to reach a stronger conclusion.

**Scope:** FCA 2024 and 2025 general insurance value measures; published product-level aggregates only, comparable product/distribution-category combinations. No individual firm ranking, consumer advice or conclusions about regulatory compliance/fair value.

## Data and resources

**Data availability:** The official source is identified; the exact downloaded payload is still pending validation by Mettelo. Use the approved data pack once available or the specified official download if accessible. If neither opens, report the issue before starting.

**How to download:** Use the direct binary file links below; if they open a preview or error page, open the [publisher's download page](https://www.fca.org.uk/data/general-insurance-value-measures-data-2025) and select the named download button. Right-click and choose **Save link as…** if needed.

| Save as | Download / source |
|---|---|
| `fca_gi_value_measures_2025.xlsx` | [Save file / open](https://www.fca.org.uk/publication/data/gi-value-measures-data-2025.xlsx) |
| `fca_gi_value_measures_2024.xlsx` | [Save file / open](https://www.fca.org.uk/publication/data/gi-value-measures-data-2024.xlsx) |

Download both FCA workbooks and locate aggregate product tables. Required measures: claims acceptance, complaints as a proportion of claims, claims frequency, average payout, claims cost as a proportion of premium where published, product and distribution/category labels. Use restated historic values from the later release only if explicitly comparable and document the version. Refer to suppression and coverage notes.

**Publisher:** [Source and documentation](https://www.fca.org.uk/data/general-insurance-value-measures-data-2025) · **Alternative access:** [Publisher or documented alternative](https://www.fca.org.uk/data/general-insurance-value-measures-data). [Detailed download guide](data/DOWNLOAD_GUIDE.md) · [Source/access status](data/ACCESS_VERIFICATION.md).

**Attribution and handling:** FCA published numeric data; cite FCA, publication and legal terms https://www.fca.org.uk/legal; preserve source attribution, do not redistribute third-party content or FCA logos; link original if rights unclear. Keep restricted or large original inputs outside the delivery repository; provide source links or an approved accessible data path instead.

## Analytical requirements

Your approach is your decision. Your work must address the following questions and evidence requirements:

1. Compare claims acceptance and complaint rates across matched 2024/2025 product categories. Express rate changes in percentage points, using the published aggregate values.
2. Identify categories with lower acceptance or higher complaints, with context from claim frequency, average payout and claims-cost-to-premium ratio where published.
3. Identify suppressed, interval, missing and non-comparable product/metric observations and explain how these affect selection. Do not aggregate overlapping product categories or average firms into market rates.
4. Prioritise up to three categories with credible adverse signals, distinguish multiple signals from single-metric concerns, and state the evidence needed for a product governance review.

## Tools and approach

You may use any suitable analytical or reporting tools, including Excel, Power BI, Tableau, SQL, Python, R, Google Sheets, or a combination. A dashboard is not mandatory if an analytical report communicates the required evidence clearly. No specific language, software licence, dashboard layout or file format is prescribed. The submitted analytical work must be editable or reproducible with the chosen tools; a screenshot alone is not sufficient.

## Expected deliverables

### Deliverable 1 — Comparable claims measures analysis
- A reusable matched product/category comparison showing both-year acceptance and complaint rates, percentage-point changes, relevant 2025 payout, frequency and cost-to-premium context, and a comparability/coverage record. Include the original source labels and missing/suppressed values.
- Document how the releases were aligned, how percentages were interpreted and which products could not be compared.

Acceptable format: an editable workbook, SQL project, notebook/script, BI model, or equivalent working analysis with accessible supporting data or source references.

### Deliverable 2 — Insurance claims performance review
- A claims performance review report or dashboard showing acceptance changes, complaints versus acceptance, and contextual claim metrics for the shortlisted products. Provide the actual figures, period and reported market coverage where available.
- Explain the reasons for review, separating observed changes from assumptions about conduct or insurance value.

Acceptable format: dashboard, analytical report or presentation, with supporting figures/tables and an accessible export or preview if the authoring platform requires a licence or login.

### Deliverable 3 — Product governance review shortlist
- A governance review shortlist of up to three supported product categories. For each, show actual adverse indicator movement, contextual metrics, further data or business-mix questions, accountable review owner and proposed follow-up action.

Acceptable format: concise action brief, written recommendations or a clearly labelled recommendation section within Deliverable 2. The three outcomes must be identifiable; they need not be three separate files.

## Acceptance criteria

The project is complete when all three outcomes are present and the following evidence can be reviewed:

- Inputs are FCA product aggregates at consistent product/category/year grain; overlapping or mismatched categories are not counted together.
- Reported ranges, suppressed figures and absent observations are not treated as zero or replaced with invented point estimates; comparable cases and limitations are clear.
- Percentage-point changes and metric units reproduce the published inputs; no inappropriate firm-level averaging or unsupported interpretation of ratios.
- Each chosen product group has documented evidence and a practical investigative action. No individual insurer ranking, consumer recommendation or determination of compliance/fair value is made.
- The chosen approach is reproducible or auditable from accessible working files and sources; key figures in the decision product match the analysis. Record representative independent source checks and material limitations in a location the reviewer can identify.
- The submission is accessible to authorised Mettelo reviewers, and no unauthorised personal/restricted material or fabricated result is included.

## How to submit

1. Accept the Mettelo GitHub organisation invitation. Open your assigned delivery repository under [Mettelo](https://github.com/orgs/Mettelo/repositories), or create a **private repository owned by Mettelo** if you have permission. Recommended name: `MTL-SOLO-DA-097-<github-username>`. Use the assigned name if provided. If you cannot select Mettelo as owner, request provisioning rather than using a personal namespace.
2. Complete the analysis in your delivery repository, not in this master challenge. Organise your work so a reviewer can locate the three deliverables, source references, calculations and evidence. The provided folders and CSV headers are optional starting points, not a requirement to create separate files for every check.
3. Include a clear README in your delivery repository with the problem, tools used, source and version/access details, how to reproduce or inspect the analysis, links to the three deliverables, and any limitations or external/AI assistance. Commit your authored work; do not commit restricted or personal source data. Tag the final commit `v1.0-mettelo-submission`.
4. Submit the repository URL, tag and final commit SHA through the designated Mettelo submission channel; ensure Mettelo reviewers can access all necessary materials. See [submission guide](submission/SUBMISSION_GUIDE.md).

---

[Project brief](project/PROJECT_BRIEF.md) · [Deliverables](project/DELIVERABLES.md) · [Assessment rubric](project/ASSESSMENT_RUBRIC.md) · [Data access](data/DOWNLOAD_GUIDE.md) · [Submission guide](submission/SUBMISSION_GUIDE.md)
