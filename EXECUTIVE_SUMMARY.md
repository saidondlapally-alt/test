# Executive Summary

## Objective
Deliver a clear, reproducible analysis that demonstrates **Builder Mindset**, **Data Management**, and **Business Intent** aligned with Capital One's expectations.

## Approach (High Level)
- Preserved a single, reproducible notebook (`Solution.ipynb`) authored in Google Colab.
- Utilized open-source Python tooling for data prep, EDA, modeling (if applicable), and visualization.
- Exported visual outputs to `outputs/figures/` and tabular snapshots to `outputs/tables/` for quick review.

## Key Findings (at a glance)
- Findings are evidenced by the visuals listed below and the tabular outputs captured from the notebook.
- - **Top 10 Busiest Routes** → `/outputs/figures/027_00_Top-10-Busiest-Routes.png`
- **Top 10 Most Profitable Routes** → `/outputs/figures/031_00_Top-10-Most-Profitable-Routes.png`
- **Drivers check — Profit vs Distance (ggplot)** → `/outputs/figures/033_00_Drivers-check-Profit-vs-Distance-ggplot.png`
- **Breakeven roundtrips for recommended routes — ggplot** → `/outputs/figures/037_00_Breakeven-roundtrips-for-recommended-routes-ggplot.png`
- **Visual - Profit per RT bar (recommended routes)** → `/outputs/figures/045_00_Visual---Profit-per-RT-bar-recommended-routes.png`
- **Visual - Profit vs Occupancy (diagnostic scatter for picks)** → `/outputs/figures/047_00_Visual---Profit-vs-Occupancy-diagnostic-scatter-for-picks.png`

> Each chart is paired with a single-sentence takeaway within the notebook. Please see the "Visualizations & Key Insights" document for narrative summaries.

## Recommendations
- Prioritize actions directly supported by the strongest signals in the visuals (e.g., top/bottom performers, trend inflections, outlier drivers).  
- Where applicable, quantify expected lift or risk mitigation in terms of %, $, or time saved.  
- Enqueue follow-up experiments or data product increments to validate and expand the insights.

## Limitations & Next Steps
- Results depend on the freshness and completeness of the source data.  
- Extend modularization into `src/` for production readiness (functions for I/O, validation, transforms, and visualization).  
- If operationalized, schedule recurring data quality checks and automate export of figures/tables.
