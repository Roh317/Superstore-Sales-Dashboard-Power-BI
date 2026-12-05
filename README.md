# Superstore Sales & Performance Dashboard

[![Power BI](https://img.shields.io/badge/Tool-Microsoft%20Power%20BI-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Status](https://img.shields.io/badge/Status-Complete-success)]()
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](#license)

An interactive Power BI dashboard for analysing Superstore sales performance, profitability, regional trends, category performance, and product-level sales.

> This repository contains the completed `.pbix` report for exploring revenue, profit, profit margin, trends over time, and business performance across regions and product categories.

![Superstore Sales & Performance Overview](dashboard%20overview.png)

## Table of Contents

- [Project Overview](#project-overview)
- [Business Objectives](#business-objectives)
- [Dashboard Preview](#dashboard-preview)
- [Key Features](#key-features)
- [Dashboard Metrics](#dashboard-metrics)
- [Tools and Skills](#tools-and-skills)
- [How to Use](#how-to-use)
- [Repository Structure](#repository-structure)
- [Key Insights](#key-insights)
- [Dashboard Design](#dashboard-design)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Author](#author)
- [License](#license)

## Project Overview

This dashboard provides a consolidated view of Superstore sales and profitability data. It enables business stakeholders to monitor overall performance, identify sales patterns, compare categories and regions, and find the products contributing most to revenue.

The report supports interactive filtering by:

- Order date
- Region
- Category

## Business Objectives

The dashboard was developed to help answer key business questions:

1. How are sales and profitability changing over time?
2. Which region contributes the highest sales?
3. Which product category generates the most revenue?
4. Which products are the strongest contributors to sales?
5. How does profitability differ across regions and categories?
6. How can managers quickly identify areas requiring attention?

## Dashboard Preview

The dashboard presents a single-page executive overview titled **“Superstore Sales & Performance Overview.”**

### Dashboard Components

- Total Sales KPI
- Total Profit KPI
- Profit Margin KPI
- Sales Trend line and area chart
- Sales by Category horizontal bar chart
- Sales by Region trend chart
- Top 5 Products horizontal bar chart
- Order Date, Region, and Category slicers

## Key Features

- Interactive date filtering
- Region and category slicers
- Executive KPI cards
- Year-over-year sales trend analysis
- Category-level sales comparison
- Regional sales comparison
- Product-level ranking
- Clean, high-contrast, business-focused visual design

## Dashboard Metrics

The values displayed in the dashboard include:

| Metric | Dashboard Value | Description |
|---|---:|---|
| Total Sales | 2.33M | Total revenue generated during the selected period |
| Total Profit | 0.29M | Total profit earned during the selected period |
| Profit Margin | 12.56% | Percentage of sales retained as profit |

> Profit Margin is expected to be calculated as `Total Profit / Total Sales`. Confirm the exact measure formula inside the Power BI model before publishing it in external documentation or use cases.

## Tools and Skills

- Microsoft Power BI
- Power Query for data preparation
- DAX for calculated measures and KPIs
- Data modelling
- Interactive slicers and filters
- Business and executive dashboard design
- Sales and profitability analysis
- Visual storytelling

## How to Use

### Requirements

- Microsoft Power BI Desktop
- Access to the source dataset used within the `.pbix` report

### Open the Dashboard

1. Clone or download this repository.
2. Install Microsoft Power BI Desktop if it is not already available.
3. Open `Superstore Sales Dashboard.pbix`.
4. If prompted, review or update the model's data source path.
5. Use the slicers and filters to explore the dashboard.

```bash
git clone https://github.com/Roh317/Superstore-Sales-Dashboard-Power-BI.git
cd Superstore-Sales-Dashboard-Power-BI
```

## Repository Structure

```text
Superstore-Sales-Dashboard-Power-BI/
├── README.md
├── Superstore Sales Dashboard.pbix
└── dashboard-preview.png
```

> The `dashboard-preview.png` file should show a screenshot of the complete dashboard. It is referenced above so the README is ready for that image to be added.

## Key Insights

The dashboard view shown here indicates:

- Technology is the strongest sales category at approximately 0.84M.
- Furniture sales are approximately 0.75M.
- Office Supplies sales are approximately 0.73M.
- The Technology category is the leading category by the narrowest visible measure in the category chart.
- The dashboard includes regional sales comparisons across Central, East, South, and West.
- Canon-related products appear prominently among the top-selling products in the report.

These observations describe the displayed dashboard rather than a complete analytical conclusion across every possible filter selection.

## Dashboard Design

The report uses a consistent visual system:

- Dark blue title banner
- White KPI cards with light drop shadows
- Teal as the primary visual highlight colour
- Minimal chart borders and concise labels
- Side-positioned slicer panels
- Clear visual hierarchy for executive-level use

## Limitations

- The repository does not currently include a separate source dataset or data dictionary.
- The exact measure formulas, data model relationships, and source data lineage are not documented outside the `.pbix` file.
- The current repository does not include automated export or refresh pipelines.
- The dashboard may require local data-source configuration depending on how the Power BI model was built.

## Future Improvements

- Add the source dataset and a complete data dictionary
- Document all DAX measures and Power Query transformations
- Add profit and discount analysis
- Add product and customer drill-through pages
- Add tooltip pages with additional detail
- Add year, quarter, and month-level navigation
- Add a bookmarks-based view selector
- Add export and refresh instructions
- Publish a public Power BI Service report when permitted
- Add mobile-optimised dashboard views

## Author

**Rohit Nair**

- GitHub: [@Roh317](https://github.com/Roh317)
- Portfolio: [Superstore Sales Dashboard](https://github.com/Roh317/Superstore-Sales-Dashboard-Power-BI)

## License

This project is available for educational and portfolio use. A formal software license was not previously included in the repository. The MIT badge above is intended as a suggested license only until an actual `LICENSE` file is added.
