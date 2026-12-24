# MIS and data analytics portfolio

## 2025 dashboard release

Select a group in B2 of the executive workbook. The charts compare monthly operating results with 2024. Each case uses synthetic Indian business data and a separate external US benchmark. Previews are LibreOffice renders. Extract the Power BI archive and open Management/Sales.pbip. Native Excel, Power Query, visual interaction and DAX checks still need Windows desktop testing. No PBIX is supplied.

| Project | Workbook | Preview | Power BI source | Evidence |
|---|---|---|---|---|
| [FMCG](https://github.com/mohansai-analytics/fmcg-sales-mis-bi) | [Executive](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/blob/04e5777c0d09f7ab5f214d1ac375c24b3ef01e44/Executive.xlsx) | [Image](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/blob/04e5777c0d09f7ab5f214d1ac375c24b3ef01e44/Executive.png) | [PBIP](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/blob/04e5777c0d09f7ab5f214d1ac375c24b3ef01e44/Management_PBIP.zip) | [Test record](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/blob/04e5777c0d09f7ab5f214d1ac375c24b3ef01e44/Dashboard_QA.md) |
| [HR](https://github.com/mohansai-analytics/hr-workforce-mis) | [Executive](https://github.com/mohansai-analytics/hr-workforce-mis/blob/ff31cb58638c272dbea51d63229fb9733a420cef/Executive.xlsx) | [Image](https://github.com/mohansai-analytics/hr-workforce-mis/blob/ff31cb58638c272dbea51d63229fb9733a420cef/Executive.png) | [PBIP](https://github.com/mohansai-analytics/hr-workforce-mis/blob/ff31cb58638c272dbea51d63229fb9733a420cef/Management_PBIP.zip) | [Test record](https://github.com/mohansai-analytics/hr-workforce-mis/blob/ff31cb58638c272dbea51d63229fb9733a420cef/Dashboard_QA.md) |
| [Retail](https://github.com/mohansai-analytics/retail-sales-profitability) | [Executive](https://github.com/mohansai-analytics/retail-sales-profitability/blob/4293d95a4a4d85a6406bac72efb24f4b40380336/Executive.xlsx) | [Image](https://github.com/mohansai-analytics/retail-sales-profitability/blob/4293d95a4a4d85a6406bac72efb24f4b40380336/Executive.png) | [PBIP](https://github.com/mohansai-analytics/retail-sales-profitability/blob/4293d95a4a4d85a6406bac72efb24f4b40380336/Management_PBIP.zip) | [Test record](https://github.com/mohansai-analytics/retail-sales-profitability/blob/4293d95a4a4d85a6406bac72efb24f4b40380336/Dashboard_QA.md) |
| [Inventory](https://github.com/mohansai-analytics/inventory-supply-chain-mis) | [Executive](https://github.com/mohansai-analytics/inventory-supply-chain-mis/blob/a6efa1e588f7cc4d63eca5613ef2cfeae3964fb3/Executive.xlsx) | [Image](https://github.com/mohansai-analytics/inventory-supply-chain-mis/blob/a6efa1e588f7cc4d63eca5613ef2cfeae3964fb3/Executive.png) | [PBIP](https://github.com/mohansai-analytics/inventory-supply-chain-mis/blob/a6efa1e588f7cc4d63eca5613ef2cfeae3964fb3/Management_PBIP.zip) | [Test record](https://github.com/mohansai-analytics/inventory-supply-chain-mis/blob/a6efa1e588f7cc4d63eca5613ef2cfeae3964fb3/Dashboard_QA.md) |
| [Finance](https://github.com/mohansai-analytics/financial-operational-mis) | [Executive](https://github.com/mohansai-analytics/financial-operational-mis/blob/7577996855c1e1626b6b4b75fe77b86df56cb272/Executive.xlsx) | [Image](https://github.com/mohansai-analytics/financial-operational-mis/blob/7577996855c1e1626b6b4b75fe77b86df56cb272/Executive.png) | [PBIP](https://github.com/mohansai-analytics/financial-operational-mis/blob/7577996855c1e1626b6b4b75fe77b86df56cb272/Management_PBIP.zip) | [Test record](https://github.com/mohansai-analytics/financial-operational-mis/blob/7577996855c1e1626b6b4b75fe77b86df56cb272/Dashboard_QA.md) |

[Dashboard verification](Dashboard_Release.md) · [Dashboard defect register](Dashboard_Defects.csv)

## Project details

Five operating cases use simulated Indian data. Each has a separate US benchmark sourced through FRED. The operating figures illustrate management decisions and do not describe an actual company.

Open **Operations** to explore a scenario in Excel or **Review** for the public benchmark. Use **Code → Download ZIP** in the project repository for its current files. The ZIP stored inside each project preserves the original version.

| Management question | US source and observations | Simulated input | Files |
|---|---|---|---|
| [FMCG · Sales against plan](https://github.com/mohansai-analytics/fmcg-sales-mis-bi) | Census · 1,254 | 80,200 invoice lines | [Operations](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/blob/04e5777c0d09f7ab5f214d1ac375c24b3ef01e44/Operations.xlsx) · [Review](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/blob/04e5777c0d09f7ab5f214d1ac375c24b3ef01e44/Review.xlsx) · [PDF](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/blob/04e5777c0d09f7ab5f214d1ac375c24b3ef01e44/Management.pdf) · [SQL results](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/tree/04e5777c0d09f7ab5f214d1ac375c24b3ef01e44/Query_Results) · [PBIP](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/tree/04e5777c0d09f7ab5f214d1ac375c24b3ef01e44/PowerBI) |
| [HR · Staffing and payroll](https://github.com/mohansai-analytics/hr-workforce-mis) | BLS · 1,244 | 12,514 employee-months | [Operations](https://github.com/mohansai-analytics/hr-workforce-mis/blob/ff31cb58638c272dbea51d63229fb9733a420cef/Operations.xlsx) · [Review](https://github.com/mohansai-analytics/hr-workforce-mis/blob/ff31cb58638c272dbea51d63229fb9733a420cef/Review.xlsx) · [PDF](https://github.com/mohansai-analytics/hr-workforce-mis/blob/ff31cb58638c272dbea51d63229fb9733a420cef/Management.pdf) · [SQL results](https://github.com/mohansai-analytics/hr-workforce-mis/tree/ff31cb58638c272dbea51d63229fb9733a420cef/Query_Results) · [PBIP](https://github.com/mohansai-analytics/hr-workforce-mis/tree/ff31cb58638c272dbea51d63229fb9733a420cef/PowerBI) |
| [Retail · Returns and margins](https://github.com/mohansai-analytics/retail-sales-profitability) | Census · 208 | 26,578 receipts | [Operations](https://github.com/mohansai-analytics/retail-sales-profitability/blob/4293d95a4a4d85a6406bac72efb24f4b40380336/Operations.xlsx) · [Review](https://github.com/mohansai-analytics/retail-sales-profitability/blob/4293d95a4a4d85a6406bac72efb24f4b40380336/Review.xlsx) · [PDF](https://github.com/mohansai-analytics/retail-sales-profitability/blob/4293d95a4a4d85a6406bac72efb24f4b40380336/Management.pdf) · [SQL results](https://github.com/mohansai-analytics/retail-sales-profitability/tree/4293d95a4a4d85a6406bac72efb24f4b40380336/Query_Results) · [PBIP](https://github.com/mohansai-analytics/retail-sales-profitability/tree/4293d95a4a4d85a6406bac72efb24f4b40380336/PowerBI) |
| [Inventory · Stock availability](https://github.com/mohansai-analytics/inventory-supply-chain-mis) | Census · 1,254 | 2,880 stock records | [Operations](https://github.com/mohansai-analytics/inventory-supply-chain-mis/blob/a6efa1e588f7cc4d63eca5613ef2cfeae3964fb3/Operations.xlsx) · [Review](https://github.com/mohansai-analytics/inventory-supply-chain-mis/blob/a6efa1e588f7cc4d63eca5613ef2cfeae3964fb3/Review.xlsx) · [PDF](https://github.com/mohansai-analytics/inventory-supply-chain-mis/blob/a6efa1e588f7cc4d63eca5613ef2cfeae3964fb3/Management.pdf) · [SQL results](https://github.com/mohansai-analytics/inventory-supply-chain-mis/tree/a6efa1e588f7cc4d63eca5613ef2cfeae3964fb3/Query_Results) · [PBIP](https://github.com/mohansai-analytics/inventory-supply-chain-mis/tree/a6efa1e588f7cc4d63eca5613ef2cfeae3964fb3/PowerBI) |
| [Finance · Budget variance](https://github.com/mohansai-analytics/financial-operational-mis) | Treasury · 1,662 | 1,152 cost records | [Operations](https://github.com/mohansai-analytics/financial-operational-mis/blob/7577996855c1e1626b6b4b75fe77b86df56cb272/Operations.xlsx) · [Review](https://github.com/mohansai-analytics/financial-operational-mis/blob/7577996855c1e1626b6b4b75fe77b86df56cb272/Review.xlsx) · [PDF](https://github.com/mohansai-analytics/financial-operational-mis/blob/7577996855c1e1626b6b4b75fe77b86df56cb272/Management.pdf) · [SQL results](https://github.com/mohansai-analytics/financial-operational-mis/tree/7577996855c1e1626b6b4b75fe77b86df56cb272/Query_Results) · [PBIP](https://github.com/mohansai-analytics/financial-operational-mis/tree/7577996855c1e1626b6b4b75fe77b86df56cb272/PowerBI) |

## What has been checked

PostgreSQL queries were executed and reconciled with the reporting data. Excel dashboard figures and workbook structures were checked. Power Query and native Excel refresh still need desktop testing. Power BI is available as editable PBIP source only. Desktop testing, PBIX files and Power BI screenshots remain outstanding.

[Audit and findings](Audit_Report.md) · [Defect register](Defect_Register.csv) · [Project inventory](Published_Files.csv) · [Changes](Change_Log.csv) · [Index checksums](SHA256SUMS.txt)

## Excel dashboard previews

<details><summary>FMCG · Sales against plan</summary>

![FMCG operating workbook](https://raw.githubusercontent.com/mohansai-analytics/fmcg-sales-mis-bi/04e5777c0d09f7ab5f214d1ac375c24b3ef01e44/Operations.png)

</details>

<details><summary>HR · Staffing and payroll</summary>

![HR operating workbook](https://raw.githubusercontent.com/mohansai-analytics/hr-workforce-mis/ff31cb58638c272dbea51d63229fb9733a420cef/Operations.png)

</details>

<details><summary>Retail · Returns and margins</summary>

![Retail operating workbook](https://raw.githubusercontent.com/mohansai-analytics/retail-sales-profitability/4293d95a4a4d85a6406bac72efb24f4b40380336/Operations.png)

</details>

<details><summary>Inventory · Stock availability</summary>

![Inventory operating workbook](https://raw.githubusercontent.com/mohansai-analytics/inventory-supply-chain-mis/a6efa1e588f7cc4d63eca5613ef2cfeae3964fb3/Operations.png)

</details>

<details><summary>Finance · Budget variance</summary>

![Finance operating workbook](https://raw.githubusercontent.com/mohansai-analytics/financial-operational-mis/7577996855c1e1626b6b4b75fe77b86df56cb272/Operations.png)

</details>
