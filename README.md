## Project Overview

An end-to-end executive Power BI dashboard analyzing 99,441 orders, 96,096 customers, and 13.59M in sales across the Brazilian Olist e-commerce marketplace (Jan 2017 – Aug 2018). The report connects revenue performance, regional distribution, payment behavior, fulfillment efficiency, and customer review ratings into a single interactive view.


## Tools & Techniques Used

• Power Query: Data cleaning, handling missing values, Merging, Text Standardization and formatting multi-table datasets.
• Data Modeling: Built a star-schema relationship across orders, customers, payments, reviews,Interactive Visuals, Cross-Filtering and product categories.
• DAX Measures: Created custom KPIs for Total Sales, Average Order Value (AOV), Delivery Rate, Cancellation Rate, and Freight Costs.Calculated Measures & Time/Status Filtering


## Key Metrics & Insights

• Revenue Growth & Seasonality: Monthly revenue grew steadily throughout 2017, peaking sharply during November 2017 (Black Friday) before sustaining an ~850K–1M monthly run rate across 2018.
• Delivery Timeliness vs. Customer Satisfaction: While 97.02% of orders were delivered (0.63% canceled), only 91.89% arrived on or before the estimated delivery date. That ~8.1% late-delivery gap aligns with a polarized review distribution where 1-star reviews (11.42K) outnumber 2-star (3.15K) and 3-star (8.18K) reviews combined, despite a 4.09 / 5.0 average score.
• Geographic Concentration: São Paulo (SP) leads regional sales (5.2M), followed by Rio de Janeiro (RJ) (1.82M) and Minas Gerais (MG) (1.59M).
• Payment Preferences & Top Categories: Credit Cards (12.54M) and Boleto (2.87M) account for the vast majority of total payments (16.01M, including 2.25M in freight). Health & Beauty, Watches & Gifts, and Bed, Bath & Table are the top revenue-generating product categories.


## Data Cleaning, Modeling & DAX Highlights

• ETL & Standardization (Power Query): Merged product_category_name_translation into olist_products_dataset to display clean English category names, standardized text casing (Credit Card, Delivered, Health Beauty), and mapped null categories to Other.
• Data Modeling: Configured bi-directional cross-filtering between olist_orders_dataset and olist_order_payments_dataset on order_id so payment-type slicers dynamically filter all KPIs and visuals across the report.
• Custom DAX Measures: Created measures for Total Sales, Total Orders, Average Order Value, Delivery Rate, On-Time Delivery %, Cancellation Rate, and Average Review Score.
• Time-Series Integrity: Filtered out incomplete pilot/end-of-dataset months (2016 partial records and 2018-09) on the trend chart to prevent artificial drop-offs.


## Repository Files
<img width="946" height="435" alt="image" src="https://github.com/user-attachments/assets/a971057d-e71a-4e08-9a67-dcf061b3200d" />

[View Dashboard PDF](olist-ecommerce-dashboard.pdf)

