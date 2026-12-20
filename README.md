# Retail Pharmacy Sales Analysis

**Katlego Leroala** · BrightLearn Data Analyst Assessment · South Africa

[Executive sales dashboard](https://katlego-sales-compass.lovable.app/) · Project mind map · [Full analysis](4.%20Project%20Presentation/SUBMISSION.md)

A South African retail pharmacy group wanted to understand what drove sales growth and whether to expand its Wellness Club campaign. The most important question turned out to be who belonged in the comparison group. Marketing reported **189.4%** higher spending among mailed accounts. Comparing those accounts with the campaign’s assigned holdout reduced the estimated uplift to **18.59%**.

## Scope

The BrightLearn case study contains synthetic data for 40 stores and six product categories. The analysis covers 315,182 sales lines from 1 January 2025 to 1 July 2026. It uses the retailer’s 4-4-5 fiscal calendar for monthly reporting and matched calendar months for year-on-year growth.

## What the analysis found

| Business question | Finding | Implication |
| --- | --- | --- |
| What drove growth? | Adjusted net sales grew **12.59%** from January–June 2025 to January–June 2026. Beauty contributed R4.28 million of the R8.67 million increase. | Review both unit growth and realised prices when planning the Beauty range. |
| How much did members spend? | The 6,240 accounts averaged **R21,447.27** in FY2026, including accounts with no purchases. | Counting historical tier changes as new accounts would overstate membership. |
| Which categories earned the most? | Beauty led adjusted sales. Dated costs covered only **16.39%** of adjusted sales across the 18 complete months. | Obtain historical costs before ranking categories by profit. |
| Should the campaign expand? | The estimated increase was **R1,514.17 per mailed account** against the holdout. | Verify campaign costs and shared email addresses before increasing the budget. |
| Why did the reports differ? | All 108 Marketing category-months and six March legacy category totals reconciled to the cent. | Agree on store coverage, returns, cut-off dates and the reporting calendar. |

## How the figures were checked

- **Sales integrity.** Each line was tested against gross sales less discounts plus dispensing fees. The original sales totals remain available alongside the adjusted estimates.
- **Repeated transactions.** In April 2026, 1,499 suspected repeat lines at S026 accounted for R1,152,675.93. The adjustment remains provisional pending confirmation against the till batch.
- **Campaign comparison.** The 12-week comparison used 2,422 mailed accounts and 1,054 holdout accounts. The other 2,764 accounts already spent considerably less before the campaign and were excluded from the holdout estimate.

## Dashboard

The [published dashboard](https://katlego-sales-compass.lovable.app/) compares sales by fiscal period, province, store and category. The Gold and Adjusted options show how the S026 exception affects reported sales. FY2027 P04 is the last complete period. P05 covers only ten days.

The offline dashboard and dataset are included in the full project archive.

## Repository contents

| Folder | Contents |
| --- | --- |
| 01 · Project description and raw data | Business questions, source inventory and ten synthetic CSV files in a compressed archive |
| 02 · Project planning | One-page mind map covering scope, preparation, validation and reporting |
| 03 · Data processing | Databricks notebook using Python, PySpark and SQL views |
| [04 · Project presentation](4.%20Project%20Presentation/SUBMISSION.md) | Findings, recommendations, dashboard and supporting tables |

## Reproducibility

The Databricks notebook reads the ten extracted CSVs from `/Volumes/pharmacy/retail/source`. It checks the row counts, creates missing Delta tables and runs the SQL views in sequence. The final validation checks cover transaction integrity and both report reconciliations.
