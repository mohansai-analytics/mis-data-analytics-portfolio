# MIS and data analytics portfolio

Five operating cases use simulated Indian data. Each has a separate US benchmark sourced through FRED. The operating figures illustrate management decisions and do not describe an actual company.

Open **Operations** to explore a scenario in Excel or **Review** for the public benchmark. Use **Code → Download ZIP** in the project repository for its current files. The ZIP stored inside each project preserves the original version.

| Management question | US source and observations | Simulated input | Files |
|---|---|---|---|
| [FMCG · Sales against plan](https://github.com/mohansai-analytics/fmcg-sales-mis-bi) | Census · 1,254 | 80,200 invoice lines | [Operations](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/blob/1fafde2fe41899e2606715c5f779b4b46c2a9574/Operations.xlsx) · [Review](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/blob/1fafde2fe41899e2606715c5f779b4b46c2a9574/Review.xlsx) · [PDF](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/blob/1fafde2fe41899e2606715c5f779b4b46c2a9574/Management.pdf) · [SQL results](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/tree/1fafde2fe41899e2606715c5f779b4b46c2a9574/Query_Results) · [PBIP](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/tree/1fafde2fe41899e2606715c5f779b4b46c2a9574/PowerBI) |
| [HR · Staffing and payroll](https://github.com/mohansai-analytics/hr-workforce-mis) | BLS · 1,244 | 12,514 employee-months | [Operations](https://github.com/mohansai-analytics/hr-workforce-mis/blob/e4f7857fa1940856195e5b8c6d9f9efd6257f3b2/Operations.xlsx) · [Review](https://github.com/mohansai-analytics/hr-workforce-mis/blob/e4f7857fa1940856195e5b8c6d9f9efd6257f3b2/Review.xlsx) · [PDF](https://github.com/mohansai-analytics/hr-workforce-mis/blob/e4f7857fa1940856195e5b8c6d9f9efd6257f3b2/Management.pdf) · [SQL results](https://github.com/mohansai-analytics/hr-workforce-mis/tree/e4f7857fa1940856195e5b8c6d9f9efd6257f3b2/Query_Results) · [PBIP](https://github.com/mohansai-analytics/hr-workforce-mis/tree/e4f7857fa1940856195e5b8c6d9f9efd6257f3b2/PowerBI) |
| [Retail · Returns and margins](https://github.com/mohansai-analytics/retail-sales-profitability) | Census · 208 | 26,578 receipts | [Operations](https://github.com/mohansai-analytics/retail-sales-profitability/blob/097e63fbb47995ea52d121a6a1e779bcc45cc57b/Operations.xlsx) · [Review](https://github.com/mohansai-analytics/retail-sales-profitability/blob/097e63fbb47995ea52d121a6a1e779bcc45cc57b/Review.xlsx) · [PDF](https://github.com/mohansai-analytics/retail-sales-profitability/blob/097e63fbb47995ea52d121a6a1e779bcc45cc57b/Management.pdf) · [SQL results](https://github.com/mohansai-analytics/retail-sales-profitability/tree/097e63fbb47995ea52d121a6a1e779bcc45cc57b/Query_Results) · [PBIP](https://github.com/mohansai-analytics/retail-sales-profitability/tree/097e63fbb47995ea52d121a6a1e779bcc45cc57b/PowerBI) |
| [Inventory · Stock availability](https://github.com/mohansai-analytics/inventory-supply-chain-mis) | Census · 1,254 | 2,880 stock records | [Operations](https://github.com/mohansai-analytics/inventory-supply-chain-mis/blob/8190b6b5d265e55987345258823392046855f50b/Operations.xlsx) · [Review](https://github.com/mohansai-analytics/inventory-supply-chain-mis/blob/8190b6b5d265e55987345258823392046855f50b/Review.xlsx) · [PDF](https://github.com/mohansai-analytics/inventory-supply-chain-mis/blob/8190b6b5d265e55987345258823392046855f50b/Management.pdf) · [SQL results](https://github.com/mohansai-analytics/inventory-supply-chain-mis/tree/8190b6b5d265e55987345258823392046855f50b/Query_Results) · [PBIP](https://github.com/mohansai-analytics/inventory-supply-chain-mis/tree/8190b6b5d265e55987345258823392046855f50b/PowerBI) |
| [Finance · Budget variance](https://github.com/mohansai-analytics/financial-operational-mis) | Treasury · 1,662 | 1,152 cost records | [Operations](https://github.com/mohansai-analytics/financial-operational-mis/blob/2c43c1b3e4df567d271f3b1102bec7f281d9ccf8/Operations.xlsx) · [Review](https://github.com/mohansai-analytics/financial-operational-mis/blob/2c43c1b3e4df567d271f3b1102bec7f281d9ccf8/Review.xlsx) · [PDF](https://github.com/mohansai-analytics/financial-operational-mis/blob/2c43c1b3e4df567d271f3b1102bec7f281d9ccf8/Management.pdf) · [SQL results](https://github.com/mohansai-analytics/financial-operational-mis/tree/2c43c1b3e4df567d271f3b1102bec7f281d9ccf8/Query_Results) · [PBIP](https://github.com/mohansai-analytics/financial-operational-mis/tree/2c43c1b3e4df567d271f3b1102bec7f281d9ccf8/PowerBI) |

## What has been checked

PostgreSQL queries were executed and reconciled with the reporting data. Excel dashboard figures and workbook structures were checked. Power Query and native Excel refresh still need desktop testing. Power BI is available as editable PBIP source only. Desktop testing, PBIX files and Power BI screenshots remain outstanding.

[Audit and findings](Audit_Report.md) · [Defect register](Defect_Register.csv) · [Project inventory](Published_Files.csv) · [Changes](Change_Log.csv) · [Index checksums](SHA256SUMS.txt)

## Excel dashboard previews

<details><summary>FMCG · Sales against plan</summary>

![FMCG operating workbook](https://raw.githubusercontent.com/mohansai-analytics/fmcg-sales-mis-bi/1fafde2fe41899e2606715c5f779b4b46c2a9574/Operations.png)

</details>

<details><summary>HR · Staffing and payroll</summary>

![HR operating workbook](https://raw.githubusercontent.com/mohansai-analytics/hr-workforce-mis/e4f7857fa1940856195e5b8c6d9f9efd6257f3b2/Operations.png)

</details>

<details><summary>Retail · Returns and margins</summary>

![Retail operating workbook](https://raw.githubusercontent.com/mohansai-analytics/retail-sales-profitability/097e63fbb47995ea52d121a6a1e779bcc45cc57b/Operations.png)

</details>

<details><summary>Inventory · Stock availability</summary>

![Inventory operating workbook](https://raw.githubusercontent.com/mohansai-analytics/inventory-supply-chain-mis/8190b6b5d265e55987345258823392046855f50b/Operations.png)

</details>

<details><summary>Finance · Budget variance</summary>

![Finance operating workbook](https://raw.githubusercontent.com/mohansai-analytics/financial-operational-mis/2c43c1b3e4df567d271f3b1102bec7f281d9ccf8/Operations.png)

</details>
