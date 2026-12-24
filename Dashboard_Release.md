# Dashboard release verification

These five revisions supersede the project snapshots in the [earlier audit](Audit_Report.md). The previous register and change log remain historical records. The latest [inventory](Published_Files.csv) covers the project repositories only.

| Revision | Files matched | Synthetic group-months | External periods | DAX checks prepared |
|---|---:|---:|---:|---:|
| [FMCG](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/commit/04e5777c0d09f7ab5f214d1ac375c24b3ef01e44) | 230 | 2880 | 418 | 32 |
| [HR](https://github.com/mohansai-analytics/hr-workforce-mis/commit/ff31cb58638c272dbea51d63229fb9733a420cef) | 90 | 120 | 311 | 12 |
| [Retail](https://github.com/mohansai-analytics/retail-sales-profitability/commit/4293d95a4a4d85a6406bac72efb24f4b40380336) | 88 | 192 | 104 | 10 |
| [Inventory](https://github.com/mohansai-analytics/inventory-supply-chain-mis/commit/a6efa1e588f7cc4d63eca5613ef2cfeae3964fb3) | 91 | 96 | 418 | 11 |
| [Finance](https://github.com/mohansai-analytics/financial-operational-mis/commit/7577996855c1e1626b6b4b75fe77b86df56cb272) | 91 | 144 | 554 | 11 |

## FIXED AND VERIFIED

All five executive workbooks passed recalculation in LibreOffice with the full selection and one filtered selection each. The annual group breakdowns, benchmark cards and monthly amounts were checked against source tables and prior PostgreSQL exports. GitHub downloads matched all 590 project files by SHA-256. Each repository adds Executive.xlsx, Executive.png, Management_PBIP.zip, Reconciled.csv, Dashboard_QA.md and Dashboard_Defects.csv and updates README.md and Current_SHA256.txt.

## FIXED BUT NOT INDEPENDENTLY VERIFIED

The new Power BI source archives replace duplicated trends with paired series. All 194 visual definitions passed field and page-bound checks. Expected values cover 76 measures. No DAX runtime results are claimed.

## BLOCKED BY ENVIRONMENT

Microsoft Excel and Power BI Desktop are unavailable in the Linux workspace. Native PivotTable and Power Query refresh, interactive visual testing and PBIX export require those applications.

## STILL OPEN

Run the DAX tests, verify filters and refresh on Windows, then capture screenshots and save tested PBIX files. Finance output and revenue remain scenario assumptions outside the SQL reconciliation.
