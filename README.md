# Retail Sales Analysis

Cleaning a messy retail sales dataset and extracting business KPIs and insights using spreadsheet analysis (Google Sheets).

## Business Problem
A raw retail sales export arrived with inconsistent formatting — mixed date formats, numbers stored as text, duplicated-looking rows, and missing values. The goal: turn it into trustworthy data and answer where the company's revenue actually comes from.

## Tools
Google Sheets — `TRIM`, `PROPER`, `SPLIT`, `SUBSTITUTE`, `VALUE`, `DATEVALUE`, `COUNTIF`, `COUNTIFS`, `SUMIF`.

## Data Cleaning Steps
- Preserved the raw data on a separate tab; performed all cleaning on a copy (reproducibility).
- Standardized customer names and categories (removed stray spaces, fixed inconsistent capitalization).
- Split a combined `City|Province` field into separate columns.
- Converted sales figures from text (e.g. `$1,200`) into real numbers.
- Standardized mixed-format dates; corrected one ambiguous date (`10-01-2024`) to Jan 10 based on order sequence.
- Flagged a missing quantity rather than fabricating a value.
- Detected a suspected duplicate transaction using a multi-column signature check.

## Key Findings
| KPI | Value |
|---|---|
| Total Revenue | $9,255 |
| Total Orders | 10 |
| Average Order Value | $925.50 |

**Revenue by category:** Furniture $6,550 (71%) · Technology $2,500 (27%) · Office Supplies $205 (2%)

## Insights & Recommendations
- Furniture drives 71% of revenue — the business is heavily dependent on one category; protect its supply and margins while investigating why other categories lag.
- Office Supplies is only 2% of revenue — review whether to promote it or redirect resources.
- Revenue may be overstated by $1,200 due to a suspected duplicate order (1001 & 1004); confirm with the source before reporting.

## Next Steps
- Reproduce this analysis in SQL (`GROUP BY`) and build an interactive Power BI dashboard.
- Re-run the workflow on a larger real-world dataset (5,000+ rows).
