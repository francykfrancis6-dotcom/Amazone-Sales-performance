# Amazone-Sales-performance
Amazone Sales performance

Amazon Sales Performance & Analysis 
Tools: Microsoft Excel | Power BI | Power Query | DAX 
Domain: E-commerce / Retail Analytics 
Dataset: Amazon Sale Report.xlsx 
Period: March 31 – June 29, 2022

Introduction 
 E-commerce has become an important part of the modern retail industry, generating large volumes of transactional data every day. Analyzing this data helps businesses understand sales performance, product demand, customer purchasing patterns, and operational efficiency. 
This project, Amazon Sales Performance & Business Intelligence Analysis, focuses on analyzing Amazon sales transaction data using Microsoft Power BI. The main objective is to transform raw sales data into meaningful business insights through data cleaning, exploratory data analysis, interactive visualizations, and dashboard development. 
The project examines different aspects of sales performance, including revenue trends, product category performance, geographical sales distribution, order status, cancellations, fulfilment methods, shipping services, and B2B versus B2C sales. 
Power BI is used to develop interactive dashboards that allow users to explore sales information through charts, KPIs, filters, and comparative analysis. 
The ultimate goal is to identify important business patterns, highlight operational challenges, and provide data-driven recommendations that can support better business decision-making.
 
Project objectives 
1 Analyze overall sales performance. 
2 Identify top-performing product categories. 
3 Evaluate monthly and daily sales trends. 
4 Analyze sales across states and cities. 
5 Examine order status and cancellation patterns. 
6 Compare Amazon and Merchant fulfilment. 
7 Analyze shipping service performance. 
8 Compare B2B and B2C transactions. 
9 Identify product size and quantity patterns. 
10 Develop interactive Power BI dashboards.

Dataset description 
Dataset information			Details
Dataset name Amazon 			Sale Report 
File format                                                                  Excel (.xlsx) 
Total records                                                             128,808 
Unique orders                                                           120,229 
Total recorded amount                                         Approximately ₹8.35 crore 
Total quantity                                                             116,496 
Reporting period 				March–June 2022 
Product categories 				9 
Product sizes 					11 
Geographical coverage                                        State, city and postal code 
Primary tool                                                               Power BI


Dataset column groups

Group 					Columns 

Order information  				Order ID, Date, Status
Product information 				Category, Size, Qty, Amount
Fulfilment information 			Fulfilment, fulfilled-by
Shipping information 			ship-service-level, Courier Status
Geographical information 			ship-city, ship-state, ship-country,
ship-postal-code
Customer classification 			B2B
Sales channel 				Sales Channel



Important observations from workbook: 
•	12,792 records have zero quantity. 
•	18,311 records have cancelled status. 
•	Only 871 records have B2B = TRUE. 
•	There are 128,808 records but 120,229 unique order IDs.

Dashboard development
•	Sales Overview
•	Product and size
•	Sales by Location
•	Order and fulfilment

Key business insights
Insight to investigate 				Business importance

Highest-revenue product category 		              Product strategy
Lowest-revenue product category 		              Product improvement
 Highest-sales month 				Seasonal sales planning
 Highest-performing state 				Regional strategy
 Highest-performing city 				Local market opportunities
 Cancellation rate 					Order management
 Amazon vs Merchant performance		               Fulfilment strategy

Business recommendations
Analysis finding				Possible recommendation                                                     
High-performing category 			Maintain sufficient stock and monitor 
						demand
Low-performing category 			Investigate product demand and sales trends
High cancellation rate 			Investigate cancellation reasons and order 
						processes
High-performing geographical regions 	Focus regional marketing and distribution
Popular product sizes               		Improve size-based inventory planning
Fulfilment differences 			Review operational efficiency by fulfilment 
						method
Shipping service differences 		Evaluate service-level performance
B2B sales opportunities 			Explore business customer growth
	
Project limitations 
Include these limitations: 
1. The dataset covers approximately three months only. 
2. Customer IDs are unavailable, preventing customer retention analysis. 
3. Product cost information is unavailable, preventing profit calculation. 
4. Delivery and dispatch dates are unavailable, preventing delivery-time analysis. 
5. Inventory data is unavailable, preventing stock-level analysis. 
6. Cancellation reasons are unavailable, limiting root-cause analysis. 
7. The amount field includes records with different order statuses and should not automatically be treated as realized revenue.

Conclusion 
The Amazon Sales Performance and Business Intelligence Analysis project demonstrates how raw e-commerce transaction data can be transformed into meaningful business insights using Microsoft Power BI. 
Through data cleaning, preprocessing, exploratory data analysis, DAX calculations, and interactive dashboard development, the project examines important business dimensions, including sales performance, product categories, geographical distribution, order status, fulfilment methods, shipping services, and B2B versus B2C transactions. 
The analysis provides a structured understanding of sales patterns and operational activities during the available reporting period. The interactive dashboards make it easier to monitor key performance indicators, compare business segments, identify areas requiring attention, and support data-driven decision-making. 
Although the dataset has limitations regarding customer identification, product costs, inventory, and delivery timelines, it provides valuable opportunities for analyzing recorded sales and order operations. 
Overall, this project demonstrates the practical application of data analytics and business intelligence tools in transforming transactional data into actionable business information

Future scope 
You can make your project more impressive by explaining how it can be expanded. 
Integrate additional months or years of sales data. 
Add product cost and profit information.
 Include customer IDs for customer segmentation. 
Integrate inventory data for stock analysis. 
Include dispatch and delivery dates for delivery performance. 
Use forecasting to estimate future sales. 
Integrate real-time sales data. 
Develop automated reports and alerts.
