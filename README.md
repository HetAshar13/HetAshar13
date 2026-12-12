# Het Ashar

I build data pipelines for financial systems. My favorite part is tracing a number on a screen back to the events that produced it.

| [Nasdaq ITCH · LiquidityIQ](https://github.com/HetAshar13/itch-data-pipeline) | [Card reconciliation · AegisLake](https://github.com/HetAshar13/AegisLake) |
| --- | --- |
| [![Order book showing 42,500 of 50,000 shares covered](https://raw.githubusercontent.com/HetAshar13/itch-data-pipeline/main/reports/linkedin_assets/liquidityiq_execution_cost_lab.png)](https://github.com/HetAshar13/itch-data-pipeline) | [![A €100 settlement and a €99.90 ledger posting](https://raw.githubusercontent.com/HetAshar13/AegisLake/main/docs/images/original.png)](https://github.com/HetAshar13/AegisLake) |
| **Can I price all 50,000 shares?** In the synthetic example, five price levels cover 42,500. The other 7,500 stay unpriced. | **Where did ten cents go?** Replaying a duplicate changes none of the 11 assessments. A corrected ledger entry changes exactly one. |
| [40-second demo · MP4](https://raw.githubusercontent.com/HetAshar13/itch-data-pipeline/main/reports/linkedin_assets/liquidityiq.mp4) | [54-second demo · MP4](https://raw.githubusercontent.com/HetAshar13/AegisLake/main/docs/images/aegislake.mp4) |

In a separate run on the University of Luxembourg’s Iris cluster, my SPY pipeline scanned **29,156,757 feed messages** and wrote **614,578 order book snapshots**. The [run report](https://github.com/HetAshar13/itch-data-pipeline/blob/main/reports/final_evidence_report.md) shows how I checked the Parquet output.

For payments, I used PySpark, Delta Lake and dbt to keep the original assessment available after a correction. The [SQL repair demo](https://github.com/HetAshar13/AegisLake/blob/main/docs/sql-repair.md) shows how a reviewer can trace a 100× scaling error, test a fix and record the decision.

### Two more investigations

- [Fund pricing](https://github.com/HetAshar13/nav-anomaly-platform) · How did 7,830 simulated fund prices become 95 priority cases? I combined statistical signals with daily return thresholds and made PostgreSQL preserve analyst decisions on retries.
- [Luxembourg in Power BI](https://github.com/HetAshar13/luxembourg-analytics) · Where did the dashboard’s 190K workers come from? I traced the rounded figure back to three country totals and checked the result against SQLite.
