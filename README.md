# online-retail-tableau-dashboard
# Online Retail Tableau Dashboard

An interactive business intelligence dashboard built in Tableau Public using the Online Retail II dataset.

## Dataset

- File: `online_retail_II.xlsx`
- Source: [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online%2B)
- The two yearly sheets were combined into one dataset.

## Data preparation

- Created `Sales` as quantity multiplied by price.
- Excluded cancelled invoices and rows with zero or negative quantity or price from sales calculations.
- Customer IDs that are missing are not counted in customer totals.

## Dashboard views

- Revenue, order, and customer summary figures
- Monthly sales trend
- Sales by country
- Top 10 products by sales
- Top 10 customers by sales
- Country selection and a date filter

## Dashboard

[View the Tableau Public dashboard] (https://public.tableau.com:9443/views/RetailInsightsDashboard_17959843203840/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

## Findings

Add three observations from your dashboard here—for example, the country with the highest sales, the strongest month, and the highest-selling product.

## Tools

Tableau Public, Microsoft Excel
