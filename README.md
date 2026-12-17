# Export Sales & Profitability Dashboard

Tracks revenue, net profit, margin, on-time delivery and wastage for horticulture exports (Grapes, Pomegranate, Banana, Mango, Onion) shipped to 8 countries in 2025.

**Live dashboard:** https://bhagyashri-pawar0029.github.io/export-sales-dashboard/

[View the live dashboard](https://bhagyashri-pawar0029.github.io/export-sales-dashboard/)

## Questions it answers
- Which products and countries earn the most profit?
- How much do freight costs and delay penalties reduce profit?
- Which shipments are delayed, and why?
- How much fruit is wasted?

## What I did in Power BI
- **Power Query:** removed duplicates, trimmed text, standardised country names, fixed three date formats, handled missing quantity and freight, and added `Transit_Days`, `Delay_Days` and `Is_Delayed`.
- **DAX:** revenue, net profit, margin %, wastage %, on-time %, month-on-month and YTD revenue.
- **Visuals:** KPI cards, monthly trend, profit by country and product, delay table.

![Power Query steps](screenshots/02-power-query-steps.png)

## Profit formula
`Net Profit = Revenue - Product Cost - Freight - Delay Penalty`

A shipment is **delayed** when it arrives more than 2 days later than the expected transit time for its country and transport mode.

## Live tracking
The web page re-reads `data/export_sales_clean.csv` every 60 seconds. Add rows to the CSV on GitHub and the dashboard updates after GitHub Pages rebuilds (1-2 minutes).

## Key insights
1. [Most profitable country and its margin]
2. [Product with the lowest margin]
3. [Biggest delay reason and its cost]

## Data note
Synthetic practice dataset, not real company data. Rows with missing quantity or freight cost were removed.

## Tools
Power BI, Power Query, DAX, HTML, JavaScript, Chart.js, GitHub Pages. The web page was built with AI assistance (Claude).

**Author:** Bhagyashri Satish Pawar, B.Voc. Agri Business Management
