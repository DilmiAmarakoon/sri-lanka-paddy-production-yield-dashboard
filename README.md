# Sri Lanka Paddy Production & Yield Dashboard

An interactive Power BI report for comparing paddy production, harvested area, and yield across Sri Lankan districts for the **2024/25 Maha** and **2025 Yala** cultivation seasons.

## Dashboard pages

| Page | Features |
| --- | --- |
| National Overview | Total production, gross harvested area, and yield KPI cards, a Top 5 Producing Districts chart, and a side-by-side production comparison for Maha and Yala. |
| District Performance | A seasonal filter, a Production / Yield selector that changes the district ranking, and a district summary table with both metrics. |
| Season Comparison | A district selector and a side-by-side summary of production, gross harvested area, and yield for both seasons. |

## Data source

The [Sri Lanka Department of Census and Statistics – Paddy Statistics](https://www.statistics.gov.lk/Agriculture/%20StaticalInformation/PaddyStatistics) provides the district-level tables used in this report. The source PDFs use metric units and include district-level cultivation area, harvested area, production, and yield.

Power Query was used to extract the PDF tables, align district names with their figures, standardize column names and numeric types, remove national total rows, and append the two seasons. The combined table, `PaddyProduction`, has 50 records, one per district and season across 25 districts. Source values marked as unavailable are stored as null and displayed as a dash in the comparison tables.

## Metrics

| Metric | Calculation |
| --- | --- |
| Total Production (MT) | Sum of paddy production in metric tons. |
| Total Harvested Area (ha) | Sum of gross harvested area in hectares. |
| Yield per Hectare (kg/net ha) | Total production converted to kilograms and divided by total net harvested area in the current filter context. |

The Maha season spans 2024 and 2025. It is grouped under harvest year 2025 in the model so it can be compared with 2025 Yala.

## Tools and implementation

- **Power BI Desktop** for report pages, slicers, and navigation.
- **Power Query** for PDF extraction, data cleaning, and transformation.
- **DAX** for the report measures, district rankings, and dynamic HTML.
- **HTML and CSS** for the KPI cards, charts, and summary tables rendered through the **HTML Content** custom visual.

## Open the report

1. Download the `.pbix` file and open it in Power BI Desktop.
2. On **National Overview**, select Maha or Yala to update the KPI cards and the district ranking. The season comparison chart continues to show both seasons.
3. On **District Performance**, switch between **Production** and **Yield** to change the ranking.
4. On **Season Comparison**, select a district to compare its results across both seasons.

To refresh the report, download the original metric-unit PDFs from the data source above. In Power BI Desktop, open **Transform data → Data source settings** and update the PDF paths if they differ from your local paths.

## Scope

This report compares two cultivation seasons. Production and yield are distinct measures, so a district can rank differently on each metric. 
