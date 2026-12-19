# Superstore Sales Analysis

Exploratory data analysis of retail sales data using Python, Pandas, NumPy, Matplotlib and Seaborn.

## Project Overview

This project cleans a retail sales dataset and analyses it to find which categories, regions, customers and time periods bring in the most sales, and how shipping modes affect delivery time.

## Dataset

- **Source:** Superstore Sales dataset from Kaggle [https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting]
- **Size:** 9,800 rows and 18 columns (9,799 rows after cleaning)
- **Period:** January 2015 to December 2018, United States
- **Note:** This version has no Profit, Discount or Quantity columns, so the analysis is based on **Sales** only.

## Tools Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook, Power BI.


## Steps

1. **Inspected** the data: shape, data types, summary statistics, unique values.
2. **Cleaned** the data:
   - Filled 11 missing Postal Codes (all Burlington, Vermont) with the verified ZIP code.
   - Removed 1 duplicate row, found by comparing all columns except Row ID.
   - Converted Order Date and Ship Date to dates (day-first format).
3. **Created new columns:** Order Year, Order Month, Order Month Name, Delivery Days, Sales Size (High or Low, based on the median sale).
4. **Analysed and visualised** nine questions about categories, sub-categories, regions, states, time, customers, segments, shipping and the spread of sales values.
5. **Exported** the cleaned data to `superstore_cleaned.csv`.
6. **Built** an interactive Power BI dashboard with DAX measures, KPI cards, charts and slicers.

## Key Insights

- **Category:** Technology has the highest sales (about 37% of the total), followed by Furniture and Office Supplies. The three categories are fairly close.
- **Sub-category:** Phones and Chairs lead and together make up about 29% of sales. The top five sub-categories account for about 56%.
- **Region and state:** West and East bring in about 61% of sales. California and New York together account for about a third.
- **Time:** Sales dipped slightly in 2016, then grew strongly to about 722,000 in 2018, roughly 50% above 2015. November is the peak month and February the lowest.
- **Customers and segment:** The top 10 customers make up only about 7% of sales, so revenue is not dependent on a few buyers. The Consumer segment accounts for about half of all sales.
- **Shipping:** Median delivery time is about 5 days for Standard Class, 3 for Second Class, 2 for First Class and 0 for Same Day.

## Limitations

- The dataset has no profit column, so findings show sales, not profitability.
- Monthly totals combine all four years.

## Charts

### Sales by Category
![Sales by Category](charts/01_sales_by_category.png)

### Top 10 States by Sales
![Top 10 States](charts/02_top_10_states.png)

### Sales by Year and Month
![Sales by Year and Month](charts/03_sales_by_year_and_month.png)

### Delivery Days by Ship Mode
![Delivery Days by Ship Mode](charts/04_delivery_days_by_ship_mode.png)

## Project Structure


superstore-sales-analysis/
├── analysis.ipynb
├── train.csv
├── superstore_cleaned.csv
├── superstore-dashboard.pbix
├── charts/
└── README.md


## How to Run

1. Install the libraries: `pip install pandas numpy matplotlib seaborn'.
2. Open `analysis.ipynb` in Jupyter or VS Code.
3. Run all cells from top to bottom.
4. To view the dashboard, open `superstore-dashboard.pbix` in Power BI Desktop (Windows).

## Power BI Dashboard

An interactive one-page dashboard built from `superstore_cleaned.csv`, with 4 KPI cards, 6 charts and slicers for year, region and category. The measures (Total Sales, Total Orders, Total Customers and Average Delivery Days) are written in DAX.

![Power BI Dashboard](charts/05_powerbi_dashboard.png.png)

The Power BI file is `superstore-dashboard.pbix`.
