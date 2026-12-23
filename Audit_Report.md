# Portfolio verification · 23 December 2026

The audit covers five project revisions and the portfolio index. A finding is one distinct problem per repository, regardless of how many files it affects. Open items are missing desktop validation or deliverables. Fixed means the change is present in the source or workbook. It does not certify unexecuted desktop behavior.

| Repository | Findings | Fixed | Open | Added or changed paths | Total files | Status |
|---|---:|---:|---:|---:|---:|---|
| Portfolio | 3 | 3 | 0 | 6 | 6 | Index revised |
| [FMCG](https://github.com/mohansai-analytics/fmcg-sales-mis-bi/commit/1fafde2fe41899e2606715c5f779b4b46c2a9574) | 4 | 2 | 2 | 4 | 224 | Desktop checks pending |
| [HR](https://github.com/mohansai-analytics/hr-workforce-mis/commit/e4f7857fa1940856195e5b8c6d9f9efd6257f3b2) | 7 | 5 | 2 | 77 | 84 | Desktop checks pending |
| [Retail](https://github.com/mohansai-analytics/retail-sales-profitability/commit/097e63fbb47995ea52d121a6a1e779bcc45cc57b) | 8 | 6 | 2 | 75 | 82 | Desktop checks pending |
| [Inventory](https://github.com/mohansai-analytics/inventory-supply-chain-mis/commit/8190b6b5d265e55987345258823392046855f50b) | 9 | 7 | 2 | 78 | 85 | Desktop checks pending |
| [Finance](https://github.com/mohansai-analytics/financial-operational-mis/commit/2c43c1b3e4df567d271f3b1102bec7f281d9ccf8) | 8 | 6 | 2 | 78 | 85 | Desktop checks pending |
| **Total** | 39 | 29 | 10 | 318 | 566 | |

## Reconciliation evidence

* **FMCG** · Removed 200 duplicate lines from 80,200 inputs. The 80,000 accepted lines cover 29,647 orders. Net sales were INR 182,315,676.80 and gross profit INR 47,241,205.28 across the full case. The dashboard opens on a single year.
* **HR** · 12,514 employee-months reconcile to 120 team-months. Public worker flows are separate from company headcount.
* **Retail** · 26,578 receipts reconcile to 192 store-months. The decimal arithmetic correction did not change the reconciled totals.
* **Inventory** · 96 group-months. No opening-stock or order-receipt breaks across 2,760 transitions. Demand exceeded supply by 11,129 packs. Fill rate was 96.9308%.
* **Finance** · 144 group-months. Among 554 US months, 112 reported balances differ from receipts less outlays by at most USD 1 million. The cause is unresolved. Both values remain available. Company output and revenue are assumptions.

## Test coverage

PostgreSQL 16.2 ran in isolated local databases. The project folders include scripts and result exports. Excel checks included workbook structure, formula errors, chart references, PivotTable definitions and dashboard figures. The ten primary workbooks contain six PivotTables and 15 ordinary charts. No native PivotChart or slicer functionality is certified. PNG and PDF previews are static.

Six PBIP sources across 20 pages were checked at source level, including model paths, measure definitions and visual references. Power BI Desktop and native Excel were unavailable on Linux. There is no PBIX, live DAX comparison or Power BI screenshot. Embedded snapshots do not automatically follow edited CSVs.

## File controls

All 560 project files matched fresh GitHub downloads by SHA-256. The five original backups passed archive and checksum checks. Historical copies may differ from corrected files. Published_Files.csv lists the five project trees only. Change_Log.csv records 312 changed project paths since the audit baseline. The index updates README.md and Published_Files.csv and adds this report, the change log, defect register and SHA256SUMS.txt. Its checksum file excludes itself. Counts exclude temporary publication workflows removed from the final trees.
