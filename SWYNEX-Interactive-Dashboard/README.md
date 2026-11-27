# SWYNEX Interactive Dashboard: Cafe Sales 2023

An interactive sales dashboard built from the cleaned and analysed dataset of Tasks 1 and 2. It is a custom web dashboard (HTML, CSS and JavaScript with hand-drawn SVG charts) that runs in any browser, with no install and no server.

![Dashboard](dashboard.png)

## What it shows
- **5 KPIs:** revenue, orders, average order value, units sold and top item. Each shows context, such as its share of all sales.
- **6 charts:** revenue by item, average daily revenue by month, by weekday, revenue by location, revenue by payment method, and orders by order value.
- **Key findings panel** that summarises the Task 2 insights, plus a live data-quality note.

## Interactivity
- **Filters:** date range, location, payment method and item (chips).
- **Click to cross-filter:** click a bar in the item, location or payment chart and every KPI and chart updates. Click it again to clear.
- **Reset filters** and **Download CSV** of the current selection.

## Main findings
1. Price drives revenue: Coffee has the most orders but 8.8% of revenue, Salad has 21.4%.
2. Salad, Sandwich and Smoothie carry 51.8% of revenue.
3. Average daily revenue stays between $222 and $245 in every month (no seasonality).
4. In-store 50.6% and takeaway 49.4% of known-location revenue; payment methods about one third each.
5. No anomalies in order values ($1 to $25).

## Notes on the data
- Location is unknown for 39.6% of orders and payment method for 31.8%. The location and payment charts show known values only, and the data-quality note updates with every filter.
- The data is synthetic practice data from Kaggle.

## Run it
Open `index.html` in a browser. To regenerate the data file from the CSV: `python build_data.py`.

## Files
`index.html`, `style.css`, `app.js` (dashboard) | `data.js` (compact data built by `build_data.py`) | `data/cleaned_cafe_sales.csv` (source from Task 1)
