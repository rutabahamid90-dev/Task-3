# Task 03 – Business Intelligence & Dashboard Development

**Devixo Solutions – Data Science Internship Program (Week 3)**

## Project description
Transforms raw retail sales data into actionable insights: data cleaning, feature engineering, KPI calculation (pandas and SQL), an interactive dashboard, a business report (executive summary, 15 insights, 10 recommendations) and a sales forecast (bonus).

## Dataset
**Sample Superstore** – real retail sales data, 9,994 order lines (2015-2018), 5,009 orders, 793 customers, 1,862 products, 4 regions. The downloaded file also had two worksheets (regional managers, returned orders) pasted under the sales rows; they were separated and used as lookup tables.

## Key results
- Sales $2.30M, profit $286k, margin 12.5%.
- Order lines discounted above 20% lost $135k; Furniture margin is only 2.5%; Central region margin 7.9%.
- Q4 = 38.2% of sales; 166 at-risk high-value customers = 34.2% of sales.
- 2019 forecast about $796k (backtest error about 17% per month).

## Files
```
BI_Sales_Analysis.ipynb              Executed notebook (cleaning, features, KPIs, SQL, charts, forecast)
Superstore_Dashboard.html            Interactive dashboard (open in a browser; needs internet for Chart.js)
superstore_raw.csv                   Raw data as downloaded
superstore_cleaned.csv               Cleaned + engineered data (import this into Power BI / Tableau)
superstore.db                        SQLite database (table: sales)
Superstore_KPI_Summary.xlsx          Excel workbook with KPI tables (optional deliverable)
dashboard_data.json                  Data used by the HTML dashboard
BI_Dashboard_Business_Report.pdf     Business report
images/                              Charts and dashboard screenshots
```

## Tools
Python, Pandas, SQL (SQLite), Scikit-learn, Statsmodels, Matplotlib/Seaborn, Chart.js (dashboard), Excel (optional).

## Note on Power BI / Tableau
The dashboard was built as an interactive HTML page. To also provide a Power BI or Tableau file, load `superstore_cleaned.csv` (or `superstore.db`) and recreate the same views listed in Section 4 of the report.

## How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels openpyxl jupyter
jupyter notebook BI_Sales_Analysis.ipynb      # Run All
```
Open `Superstore_Dashboard.html` in a browser to use the dashboard.
