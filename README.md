# Amazon Pulse – Marketplace Analytics Dashboard

An interactive Power BI dashboard designed to analyse Amazon India sales performance, order trends, product category performance and fulfilment patterns.

## Project Overview

Amazon Pulse is a business intelligence project built using Power BI and Excel. It transforms raw sales/order data into an interactive dashboard to support data-driven business analysis.

## Dashboard Preview

![Amazon Pulse Dashboard](Dashboard_Preview.png)

## Tools & Technologies

- Microsoft Power BI
- Microsoft Excel
- DAX
- Data Cleaning and Transformation
- Data Visualisation

## Key Performance Indicators

- Recorded Sales
- Total Orders
- Average Order Value (AOV)
- Units Recorded
- Cancellation Rate
- Return Rate

## Dashboard Features

1. **Monthly Sales Trend:** Tracks recorded sales across the reporting months.
2. **Sales by Product Category:** Compares sales contribution across product categories.
3. **Order Status Distribution:** Analyses the distribution of cancelled, delivered, returned and shipped/other orders.
4. **Orders by Fulfilment Type:** Compares order volumes across fulfilment channels.
5. **Interactive Filters:** Enables analysis by date, category, fulfilment type and shipping state.

## Data Preparation

The dataset was cleaned and prepared in Excel before being imported into Power BI. Preparation included:

- Checking and removing fully duplicated records.
- Reviewing missing values.
- Standardising date formats.
- Cleaning text fields.
- Formatting numeric and categorical columns.

## Key Analytical Considerations

- Recorded Sales represents the available order amount values in the dataset.
- AOV is calculated using recorded sales divided by distinct order IDs.
- Conversion rate, advertising ROAS and contribution margin are not calculated because the required session, advertising spend and cost data are not available.

## Files

- `Amazon_Pulse_Dashboard.pbix` – Power BI dashboard file.
- `Dashboard_Preview.png` – Dashboard screenshot.
- `Amazon_Sales_Cleaned.xlsx` – Cleaned dataset, if included and permitted.

## Project Objective

To demonstrate practical skills in data preparation, KPI development, DAX calculations, interactive reporting and business analytics using Power BI.

*This is an independent portfolio project using a sales/order report dataset. It is not an official Amazon dashboard or an Amazon internal analytics product.*
