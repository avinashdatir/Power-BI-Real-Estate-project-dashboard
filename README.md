# Power-BI-Real-Estate-project-dashboard

Real Estate Power BI Project: Operations and Supply Chain Dashboard
1. Sample Data Model Structure
Tables Included:
- Units Table: UnitID, Project, UnitType, Status, AreaSqFt, Price
- Suppliers Table: SupplierID, SupplierName, Material
- Orders Table: OrderID, Project, SupplierID, OrderDate, MaterialCost, DeliveryStatus, ExpectedDeliveryDate
Relationships:
- Orders[SupplierID] → Suppliers[SupplierID]
- Orders[Project] → Units[Project]
2. Power Query Transformations
•	- Rename columns for readability
•	- Change data types (dates, numbers, categories)
•	- Remove nulls or blanks in key columns
•	- Create a new column: DelayedFlag → if DeliveryStatus = 'Delayed' then 1 else 0
•	- Merge queries to enrich orders with supplier names
3. DAX Measures
•	Total Orders = COUNT(Orders[OrderID])
•	Total Material Cost = SUM(Orders[MaterialCost])
•	Delayed Orders = CALCULATE(COUNTROWS(Orders), Orders[DeliveryStatus] = "Delayed")
•	Delay % = DIVIDE([Delayed Orders], [Total Orders], 0)
•	Average Delivery Cost = AVERAGE(Orders[MaterialCost])
•	Units Sold = CALCULATE(COUNTROWS(Units), Units[Status] = "Sold")
•	Avg Unit Price = AVERAGE(Units[Price])
•	Total Construction Cost = [Total Material Cost] + SUM(Units[Price])
4. Visual and Dashboard Layout
Page 1: Project Overview
•	- KPI Cards: Total Orders, Units Sold, Avg Unit Price
•	- Bar chart: Units by Project and Status
•	- Pie chart: UnitType distribution
•	- Matrix: Unit status by Project
Page 2: Supply Chain Analytics
•	- KPI Cards: Delayed Orders, Delay %, Total Material Cost
•	- Line chart: Material Cost over Time
•	- Bar chart: Delayed Orders by Supplier
•	- Table: Orders with Delivery Status, Expected Delivery
Page 3: Supplier Performance
•	- Supplier ranking by material cost
•	- Delivery Status breakdown
•	- Material usage by supplier
•	- Treemap: Material cost per material type
5. Data Refresh, Security & Performance Optimization
🔄 Data Refresh:
•	- Schedule daily/weekly refresh from source system
•	- Use incremental refresh for large datasets
🔐 Security:
•	- Apply Row-Level Security (RLS) for project managers
•	- Control access to sensitive supplier pricing
⚙️ Performance Optimization:
•	- Use star schema relationships
•	- Avoid bidirectional filters unless necessary
•	- Pre-calculate key DAX metrics using summary tables
•	- Use slicers instead of filters when multiple fields are selected
