POWER BI RETAIL SALES DATASET
=============================

Files:
- Fact_Sales.csv: 1,000 transaction rows
- Dim_Date.csv: 365 calendar dates for 2025
- Dim_Product.csv: 30 products
- Dim_Customer.csv: 200 customers

Suggested relationships (one-to-many, single direction):
- Dim_Date[DateKey]       1 -> * Fact_Sales[DateKey]
- Dim_Product[ProductID]  1 -> * Fact_Sales[ProductID]
- Dim_Customer[CustomerID] 1 -> * Fact_Sales[CustomerID]

Suggested model:
Fact_Sales in the centre, with the three dimension tables around it.

Notes:
- All data is synthetic and created for learning; it does not represent real customers or transactions.
- Import the four CSV files directly into Power BI.
- DateKey is an integer in YYYYMMDD format. Use Dim_Date[Date] for date-axis visuals.
- No cleaning is required for the intended learning exercise.
