# Retail pharmacy sales and Wellness Club review

Katlego Leroala | BrightLearn Data Analyst Assessment

[Retail Pharmacy | Executive Sales Dashboard](https://katlego-sales-compass.lovable.app/)

`Retail.html` · `views.sql` · `Pharmacy_Retail.ipynb`

## Executive summary

Net sales grew by **12.59%** between the first halves of 2025 and 2026 after adjusting for suspected repeat transactions at S026. Beauty accounted for nearly half of the increase. Available costs cover only 16.39% of adjusted sales, so the evidence supports a sales ranking but leaves the overall profit ranking unresolved.

The March campaign produced an estimated **18.59% uplift** against the assigned holdout. The larger figure reported by Marketing includes customers outside the campaign who already spent less. A further controlled test and a review of campaign costs should precede any budget increase.

## 1. Net sales by fiscal period

FY2026 net sales were **R141,892,832.34**. FY2027 sales through 1 July 2026 were **R57,770,458.57** as supplied, or R56,617,782.64 after the provisional April adjustment explained below. FY2027 P05 contains only ten days. The monthly review therefore uses FY2027 P04, the latest complete period.

The table below shows all 102 reported sales figures. The `q1_sales` view also provides adjusted totals. I used the fiscal labels in dim_date. A five-week period gives a store an extra week of trading, so the dashboard also shows daily sales.


**Net sales by fiscal period and category (R)**

| Period | Baby | Beauty | Dispensary | Front shop | Pharmacy OTC | Wellness food |
|---|---:|---:|---:|---:|---:|---:|
| FY2026 P01 | 1,590,960.22 | 2,753,615.55 | 2,721,726.21 | 2,205,931.05 | 1,074,541.02 | 328,857.42 |
| FY2026 P02 | 1,510,246.96 | 2,795,011.02 | 2,800,008.99 | 2,134,713.18 | 1,045,102.62 | 305,675.03 |
| FY2026 P03 | 1,886,414.75 | 3,444,633.97 | 3,604,270.47 | 2,686,491.49 | 1,311,064.00 | 425,374.80 |
| FY2026 P04 | 1,492,590.69 | 2,799,365.74 | 2,808,217.31 | 2,088,999.60 | 1,034,267.30 | 357,478.22 |
| FY2026 P05 | 1,603,122.23 | 2,948,352.05 | 2,798,686.14 | 2,069,880.26 | 1,043,965.60 | 342,995.23 |
| FY2026 P06 | 1,899,261.65 | 3,569,478.44 | 3,591,297.04 | 2,605,307.40 | 1,317,230.51 | 452,476.65 |
| FY2026 P07 | 1,487,944.74 | 3,019,937.39 | 3,064,198.75 | 2,085,744.70 | 1,059,722.37 | 346,580.87 |
| FY2026 P08 | 1,726,076.07 | 3,063,379.92 | 2,987,832.55 | 2,098,358.09 | 1,080,551.16 | 379,652.30 |
| FY2026 P09 | 1,870,524.89 | 3,603,259.64 | 3,343,216.91 | 2,538,619.01 | 1,320,453.97 | 443,363.82 |
| FY2026 P10 | 1,583,743.40 | 3,178,430.51 | 3,094,675.02 | 2,176,916.78 | 1,100,247.81 | 375,290.04 |
| FY2026 P11 | 1,647,715.19 | 3,240,622.76 | 2,997,505.83 | 2,139,346.89 | 1,088,057.56 | 374,108.17 |
| FY2026 P12 | 1,992,618.18 | 3,902,007.35 | 3,665,699.58 | 2,563,199.00 | 1,328,186.09 | 477,434.22 |
| FY2027 P01 | 1,864,583.38 | 3,461,628.11 | 3,051,725.04 | 2,246,114.62 | 1,190,716.23 | 410,809.61 |
| FY2027 P02 | 2,097,150.73 | 3,886,716.50 | 3,131,989.76 | 2,443,180.38 | 1,314,512.21 | 422,257.44 |
| FY2027 P03 | 2,538,386.30 | 4,825,133.35 | 3,916,669.38 | 3,074,675.24 | 1,611,237.10 | 577,991.13 |
| FY2027 P04 | 1,695,227.81 | 3,344,873.38 | 2,996,321.19 | 2,022,231.00 | 1,080,429.24 | 393,425.47 |
| FY2027 P05 | 620,674.19 | 1,226,557.99 | 1,016,393.60 | 768,860.83 | 398,391.12 | 141,596.24 |

## 2. Wellness Club membership and annual spend

I counted **6,240 accounts** using the current row for each customer key. The 8,474 customer rows include 2,234 older tier versions. Joining sales to every version would count some purchases more than once. There are 6,000 distinct email hashes. The Club team should verify whether the 240 shared email hashes represent duplicate accounts or customers sharing an address.

All accounts joined before FY2026. Their R133,830,992.21 in sales divided by 6,240 gives **R21,447.27 per account** for that completed financial year. Three accounts had zero net spend and remain in the average. The balance of R8,061,840.13 is walk-in trade. I have kept it out of member spend. See account totals (`q2_members`).

## 3. Where growth came from

The monthly series (`q3_monthly`) covers January 2025 to June 2026. July contains one day worth R412,342.52. I excluded it and compared January to June in both years to avoid comparing different seasons.

The original H1 totals rose from R68,822,078.98 to R78,640,798.21. At S026 in April, all 2,998 lines occur in even groups with identical transaction and sale details apart from the line key. I flagged every second occurrence, retaining half of each group. That removes 1,499 lines across 694 transactions worth R1,152,675.93 net in the estimate. Retail Operations should reconcile the April till batch before any correction is posted.

On this basis, H1 2026 sales were **R77,488,122.28**, up **R8,666,043.30 (12.59%)**.

| Source | Change in rand |
|---|---:|
| Net unit volume | 4,414,069.42 |
| Realised price per unit | 3,586,000.00 |
| Unmatched or non-positive unit balances | 665,973.88 |

For each product at each store I valued the unit change at the prior year's net price. The remaining change for matched products is the price effect, including discounts and fees. I left products without positive net units in both halves separate. This avoids treating a new product as a price increase.

Beauty contributed R4.28m, nearly half the increase, split fairly evenly between price and volume. Baby added R1.77m. Dispensary added R1.18m, with zero matched price effect. S017 led with R1.09m growth, followed by S009 at R765,179 and S026 at R590,357. S032 fell R72,026. S017 has no lines for 5–25 November 2025. The November comparison depends on whether the store closed or the sales feed failed.

Growth by category and store (`q3_growth`) shows both breakdowns of the same total. Adding them together would double count growth.

## 4. Which categories earn the most?

Beauty leads adjusted net sales at R60.04m, followed by Dispensary at R56.60m. Prescription sales include the regulated medicine price. The dispensing fees earned were **R12.96m**. Reporting fees separately distinguishes the service income from the regulated value of the medicine.

The cost comparison (`q4_earnings`) covers R35.84m of R218.68m adjusted sales, only **16.39%**. I used the latest dated cost available by the sale date, including signed quantities for returns. The earliest quote is 30 November 2025. Only 575 of 798 products have a dated quote and 20 quotes have no date. I assumed the quote applied from its stated date until replaced. I did not apply future costs to earlier sales.

On covered lines, Beauty contributes R5.28m before operating costs, Front shop R4.14m and Baby R2.91m. Coverage varies by category. The available costs are insufficient to rank all categories by profit. Merchandise should confirm effective dates and supply missing cost history. Finance should confirm vendor and bank reimbursements before including them in margin. The possible recovery column is a sensitivity only.

### Reconciliation of all 18 months

| From gold to Marketing | Rand |
|---|---:|
| All sales through 1 July | 220,248,575.80 |
| Remove 1 July outside Marketing's months | −412,342.52 |
| Gold for the 18 months | 219,836,233.28 |
| Remove S017 including its returns | −17,310,781.66 |
| Reverse negative returns in the remaining stores | +4,301,066.69 |
| Remove repeated positive lines at S026 in April | −1,191,734.60 |
| Remove positive sales from 21–30 June outside S017 | −3,859,437.19 |
| Marketing extract | 201,775,346.52 |
| Unexplained difference | 0.00 |

The 108 category-month checks (`q4_bridge`) all balance. The April adjustment here is higher because the returns were already removed. This reproduces the extract, although Marketing still needs to confirm its store filter, treatment of returns and June cut-off. For monthly reporting, I recommend the gold figures for all stores and the full month, including signed returns and disclosing the April exception separately.

## 5. March activation

I measured net spend from 2 March to 24 May 2026 inclusive, keeping zero spenders. The 12 weeks before the mailing provide a baseline.

| Group | Accounts | Prior average | Post average after April adjustment |
|---|---:|---:|---:|
| Mailed | 2,422 | R8,010.13 | R9,660.43 |
| Assigned holdout | 1,054 | R8,138.39 | R8,146.26 |
| Outside the campaign | 2,764 | R1,451.45 | R1,504.88 |

I could reproduce R07's **189.4%** by comparing the mailed group with all 3,818 other accounts averaging R3,338.30. Most of the comparison group were outside the campaign and already spent considerably less.

Against the assigned holdout, the difference was **R1,514.17 per mailed account (18.59%)**, or approximately **R3,667,327 in incremental sales**. The approximate 95% interval is R838 to R2,190 per account, using the difference in means plus or minus 1.96 standard errors. Using unadjusted gold gives 18.64% and R3.79m. The decision is similar on either basis.

This estimate assumes random assignment and independent accounts. There are 72 email hashes in both campaign arms. Shared mailboxes could expose holdout members to the promotion and make the interval unreliable. Marketing should verify assignment and delivery logs, group shared contacts before randomisation and provide mailing, incentive and fulfilment costs. I recommend a further controlled test before increasing the budget. Sales uplift alone cannot establish profit.

### Next holdout

For a two-sided 5% significance level and 80% power I used the adjusted holdout mean of R8,146.26 and standard deviation of R8,882.51. A 5% lift amounts to R407.31. Assuming similar variance in both arms, the holdout size is (2.802 × standard deviation / target difference)² divided by the treatment share, rounded up.

A 70/30 design needs **5,335 holdouts and 12,447 treated accounts**. A balanced design needs 7,468 per arm. Even the whole Club is too small for this 5% target in a single independent test. With raw gold the 70/30 holdout rises to 5,374. The next test requires a wider eligible audience or a larger minimum detectable effect, with an allowance for shared contacts and attrition.

Group averages (`q5_groups`) · Adjusted test (`q5_adjusted`) · Gold test (`q5_impact`)

## 6. Review of the twelve reports

| Report | Decision and reason |
|---|---|
| R01 | Relabel as gross till activity. Its positive returns, gross values and calendar month conflict with fiscal net sales. Retain access during migration given 412 views. |
| R02 | Keep as the fiscal store sales reference. |
| R03 | Correct the definition. Counting tier rows would give 8,474. The published 6,240 agrees with accounts, so check the actual query. |
| R04 | Keep for script turnover. Separate the medicine value from the fee when discussing earnings. |
| R05 | Keep the funder breakdown. Confirm recoveries separately. |
| R06 | Keep the daily alerts. Check missing feeds before escalating trading declines. |
| R07 | Replace the all-unmailed comparison with the assigned holdout. |
| R08 | Retire third, after moving its net category view to the shared dashboard. Only 19 views. Its net definition differs from R01 despite the copy label. Retain a calendar option for existing users. |
| R09 | Retire first, subject to owner approval. Zero views in 90 days. Preserve the Baby subcategory and units breakdown for occasional requests. |
| R10 | Retire second. Four views. Add a weekly Front shop filter to R05 before switching it off. |
| R11 | Keep. Signed March script units match all four published bands. |
| R12 | Clarify the tier date. All four figures match current-tier grouping. For historical performance use the tier valid on the sale date and define the denominator. Tier reviews depend on previous spend, so the difference does not prove a tier benefit. |

Usage and definitions (`q6_reports`) · Script checks (`q6_scripts`) · Tier checks (`q6_review`)

### Why R01 and the fiscal report differ

| Step | Rand |
|---|---:|
| Published March till activity | 14,182,547.49 |
| Change returned goods from positive activity to a deduction | −521,060.92 |
| Deduct signed discounts | −769,476.50 |
| Add dispensing fees | +757,127.57 |
| Calendar March net sales | 13,649,137.64 |
| Include 23–28 February | +2,506,342.25 |
| Exclude 23–31 March | −3,929,902.90 |
| FY2027 P01 net sales | 12,225,576.99 |

A R100 return appears as positive R100 in till activity. Getting to negative R100 requires a R200 reduction. The fiscal period ran from 23 February to 22 March. Both amounts reconcile for every category (`q6_r01`).

## Measures for certification

| Measure | Grain | Definition |
|---|---|---|
| Net sales | Sales line, summed by store, category and fiscal period | Signed gross less signed discount plus dispensing fee. Include walk-ins and returns. |
| Net units | Product, store and period | Sum signed quantity. |
| Daily sales | Store or group per period | Net sales divided by elapsed calendar days from the date dimension. |
| Member count | Reporting date | Distinct joined customer keys with a valid tier record on that date. |
| Annual member spend | Account and fiscal year | Net member sales divided by eligible accounts, including zero spenders. Agree treatment of part-year joiners for future years. |
| Dispensing fees | Script line and period | Sum signed dispensing fees on prescription lines. |
| Covered margin | Costed product line | Net amount less signed units times applicable unit cost. Publish covered sales as a share of sales alongside it. |
| Campaign uplift | Campaign and assigned account | Difference in 12-week mean spend divided by the holdout mean. |

## Recommendations

1. Reconcile S026 to the April till batch and investigate S017's missing November dates before finalising store comparisons.
2. Use one fiscal net sales definition across Retail and Marketing. Require dated costs and funding confirmation before ranking profitability.
3. Keep a separate campaign holdout and verify incremental margin before approving a larger mailing.

## Appendix · Reproducing the results

The analysis runs in Databricks using the ten source CSVs in `/Volumes/pharmacy/retail/source`. The notebook reads the original filenames with or without their numerical prefixes. A fresh run requires an empty `pharmacy.retail` schema with the source volume in place.

Running `Pharmacy_Retail.ipynb` in sequence creates the Delta tables, verifies row counts and builds the views. Where the ten tables already exist, `views.sql` can run independently from top to bottom in the same schema. The backup dashboard opens offline from the extracted folder and uses a snapshot of `dashboard_data` with store names from `dim_store`.

| Validation | Result |
|---|---:|
| Distinct sales lines | 315,182 |
| Net sales across the full extract | R220,248,575.80 |
| Sales calculation errors | 0 |
| Marketing category-months reconciled | 108 of 108 |
| R01 categories reconciled | 6 of 6 |
| Total absolute difference across both reconciliations | R0.00 |
