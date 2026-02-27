# Sales Overview Dashboard

Interactive Tableau dashboard for analyzing e-commerce sales data, delivering key insights into top-performing products, regional sales distribution, and customer segments (New vs Returning).

## Key Features
- **KPIs**: Total Sales, Order Count, Average Order Value with period-over-period comparison.
- **Top Products**: Horizontal bar chart showing Top 10 by revenue/volume, color-coded by category.
- **Regional Sales**: Geographic map or stacked bar chart for sales distribution by region.
- **Customer Segments**: Donut/pie charts showing New vs Returning customer sales share (% of total).
- **Interactivity**: Global filters (Date Range, Product Category), drill-down actions, PDF/Excel export.

## Tech Stack
- **Dashboard**: Tableau Desktop/Server
- **Data**: CSV/SQL extract (100K+ records)
- **Calculations**: LOD expressions for customer segmentation (First Order Date → New/Returning)

## Business Value
Enables business users to identify sales opportunities, analyze trends/seasonality, and share insights with stakeholders through responsive, fast-loading (under 5s) visualizations.

**Live Demo**: [Tableau Public link]
**Data Prep**: Python/Power Query for validation & transformation
**Portfolio Project**: Built following complete PRD specs with acceptance criteria testing.
