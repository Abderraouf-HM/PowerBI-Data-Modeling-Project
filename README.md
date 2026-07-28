# Power BI Complex Data Modeling Project

##  Project Overview
This project focuses on advanced **Data Modeling** and **Data Transformation (ETL)** using Power BI and Power Query. The goal was to transform raw, unorganized datasets into a clean, optimized **Star Schema** capable of supporting scalable analytics and DAX reporting.

## Skills & Tools Demonstrated
- **Power BI Desktop**: Data modeling, active/inactive relationships, and measures.
- **Power Query (M Language)**: Data cleaning, schema standardization, merging queries, and step optimization.
- **Data Architecture**: Designing Star Schema relationships (1-to-Many, Many-to-1).

##  Data Architecture & Star Schema
The final model is structured around key business processes with separate Fact and Dimension tables:
- **Fact Tables**: `fact_sales`, `fact_inventory`, `fact_campaign_spend`, `fact_order_process`, `fact_promotion_coverage`, `fact_sales_targets`.
- **Dimension Tables**: `dim_product`, `dim_customer`, `dim_geo`, `dim_date`, `dim_campaign`, `dim_order_flags`.
- **Dedicated Measure Table**: `_measures` for clean DAX organization.

##  Data Model Visualization
![Star Schema Data Model](<img width="1240" height="459" alt="image" src="https://github.com/user-attachments/assets/75d1a6e6-61d9-4e0e-9f5e-bc7a2d2e44ee" />

)

## 📂 Files Included
- `PowerBI_Data_Modeling_Project.pbix`: The complete Power BI model.
- `data/`: Raw source data used for transformation.
