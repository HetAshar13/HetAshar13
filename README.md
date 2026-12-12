# Het Hargovind Ashar

I build data pipelines for financial systems. My favorite part is tracing a number on a screen back to the events that produced it.

[Order book · 40s](#user-content-liquidityiq) · [Payment reconciliation · 54s](#user-content-aegislake) · [Fund pricing and Power BI](#user-content-two-more-investigations)

### LiquidityIQ

**Can I price all 50,000 shares?** In this synthetic QQQ order book, five price levels cover 42,500 shares. I leave the other 7,500 unpriced.

https://github.com/user-attachments/assets/bb213598-5d6a-43d1-8069-1234526de62e

[Explore the Nasdaq ITCH pipeline](https://github.com/HetAshar13/itch-data-pipeline) · [Download MP4 · 40 seconds](https://raw.githubusercontent.com/HetAshar13/itch-data-pipeline/main/reports/linkedin_assets/liquidityiq.mp4)

In a separate run on the University of Luxembourg’s Iris cluster, my SPY pipeline scanned **29,156,757 feed messages** and wrote **614,578 order book snapshots**. The [run report](https://github.com/HetAshar13/itch-data-pipeline/blob/main/reports/final_evidence_report.md) shows how I checked the Parquet output.

### AegisLake

**Where did ten cents go?** A €100 payment settled in full, but the ledger recorded €99.90. In this synthetic replay, a duplicate leaves all 11 assessments unchanged. A ledger correction changes one.

https://github.com/user-attachments/assets/966c302f-efd1-46be-b158-bdee4cf40031

[Explore the reconciliation pipeline](https://github.com/HetAshar13/AegisLake) · [Download MP4 · 54 seconds](https://raw.githubusercontent.com/HetAshar13/AegisLake/main/docs/images/aegislake.mp4)

For payments, I used PySpark, Delta Lake and dbt to keep the original assessment available after a correction. The [SQL repair demo](https://github.com/HetAshar13/AegisLake/blob/main/docs/sql-repair.md) shows how a reviewer can trace a 100× scaling error, test a fix and record the decision.

### Two more investigations

- [Fund pricing](https://github.com/HetAshar13/nav-anomaly-platform) · How did 7,830 simulated fund prices become 95 priority cases? I combined statistical signals with daily return thresholds and made PostgreSQL preserve analyst decisions on retries.
- [Luxembourg in Power BI](https://github.com/HetAshar13/luxembourg-analytics) · Where did the dashboard’s 190K workers come from? I traced the rounded figure back to three country totals and checked the result against SQLite.
