# Power-BI-Assignment-2-DAX-Visualisation
1. Data Loading & Cleaning (Power Query)
•	Imported data into Power BI Desktop.
•	Removed blank rows.
•	Standardized data types.
2. Data Modeling (Model View)
•	Created relationship with List of Orders[Order ID] to Order Details[Order ID] .
•	Connected Order Details[Category] to Sales target[Category]
3. Calculated Columns (DAX)
•	Category Type: Combined Category and Sub-Category 
•	Revenue per Order: Multiplied Amount * Quantity for each row.
•	Sales Category: Categorized rows as "Above Average" or "Below Average" based on average Amount.
4. Calculated Measures (DAX)
•	Order Count: Counts the total distinct orders in the Order Details table using COUNTROWS('Order Details')
•	Average Profit in Delhi: Filtered average profit for Delhi using CALCULATE(AVERAGE('Order Details'[Profit]), 'List of Orders'[City] = "Delhi").
•	YTD Sales: Calculated cumulative sales over time using  YTD Sales = TOTALYTD(SUM('Order Details'[Amount]), 'List of Orders'[Order Date])
•	Profit Margin: Divided total Profit by total Amount using DIVIDE.
5. Data Visualization (Report View)
•	Clustered Column Chart: Compared actual sales (Amount) vs. Target by Category.
•	Donut Chart: Displayed maximum profit margin by Sub-Category.
•	Line Chart: Tracked monthly sales trends over Order Date.
•	Scatter Chart: Compared Quantity (X-axis) vs. Profit (Y-axis) by Sub-Category.
•	KPI Cards & Multi-Row Card: Displayed total sales vs. total target on single cards, and the Minimum target per segment/category on a multi-row card.
•	Matrix Visual: Cross-tabulated actual sales and targets across Category (rows) and Month (columns).
•	Treemap: Illustrated proportional sales distribution across Sub-Category.
•	Funnel Chart: Ranked [Order Count] from highest to lowest across State.
