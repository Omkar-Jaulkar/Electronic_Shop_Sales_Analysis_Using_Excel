# Electronic_Shop_Sales_Analysis_Using_Excel

An interactive sales analysis and dashboard project built in **Microsoft Excel** to track revenue, order volume, product performance, and regional trends across 11,000 transactions.

##  Project Overview
This practice project demonstrates end-to-end data analysis in Excel—from importing and cleaning external reference data using **Power Query** to building PivotTables, KPI cards, and an interactive dashboard with slicers.

- **Tool Used:** Microsoft Excel (Power Query Editor, PivotTables, Slicers)
- **Dataset:** `Electonic Shop Dataset.xlsx` (`11,000` orders, `33,072` units sold)
- **Workbook Sheets:** `Dashboard`, `Pivot Tables`, `Electronic Shop Sales Dataset`, `State & Region`

##  Key KPIs
| Metric | Value |
| :--- | :--- |
| **Total Orders** | 11,000 |
| **Total Revenue** | $17,616,915.04 |
| **Total Revenue (Delivered)** | $4,346,330.01 |
| **Average Order Value (AOV)** | $1,601.54 |
| **Total Units Ordered** | 33,072 |

##  Key Highlights
- **Top Region by Revenue:** **South** ($5.74M), followed by **West** ($4.44M), **Midwest** ($4.21M), and **Northeast** ($3.23M).
- **Peak Sales Month:** **March** ($1.70M) and **July** ($1.67M).
- **Top Product Categories:** Smart TVs ($1.63M), Graphics Cards ($1.56M), and Smartphones ($1.06M).
- **Sales Channels Analyzed:** Website, Mobile App, Physical Store, Phone, and Social Media.

##  Key Features & Techniques
- **Web Data Extraction (Get Data from Web):** Imported external state-to-region reference data directly into the `State & Region` sheet.
- **Data Cleaning with Power Query Editor:** Cleaned, standardized, and formatted the web-extracted data in Power Query before loading it into the workbook for regional mapping.
- **PivotTables & Aggregations:** Summarized revenue by month, product, region, state, and order status (`Delivered`, `In Process`, `On Hold`, `Canceled`).
- **Interactive Dashboard:** Combined Excel charts, KPI cards, and **Slicers** for dynamic filtering.

##  Data Sources & References
- **Sales Transactions:** Practice dataset included in `Electonic Shop Dataset.xlsx`.
- **State & Region Mapping:** Imported via *Get Data from Web* and cleaned in Power Query Editor from [Wikipedia – List of regions of the United States](https://en.wikipedia.org/wiki/List_of_regions_of_the_United_States) 

