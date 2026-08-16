# End-to-End E-Commerce Sales Data Pipeline (SQL ➔ Pandas ➔ Power BI)

## 📌 Project Overview
This project demonstrates the development of a complete data pipeline (ETL) designed to extract, transform, and visualize raw e-commerce transaction logs. By integrating three industry-standard tools, the project showcases a seamless transition from a raw relational database to an interactive business intelligence dashboard.

## 🛠️ Tech Stack
- **SQL (SQLite)**: Data extraction and initial filtering based on business criteria.
- **Python / Pandas**: Data cleaning, duplicate removal, and custom metric calculations.
- **Power BI**: Interactive data visualization and dashboard design.

## ⚙️ Data Pipeline Architecture (ETL)
1. **Extract**: Raw transactional data is hosted and managed within a local SQL database (`ecommerce_project.db`).
2. **Transform**: A SQL query extracts specific market segments (Customers from the United Kingdom with a `UnitPrice` > $10). In Pandas, duplicate records are purged, and a custom business metric `Total_Cost` (Quantity × UnitPrice) is calculated.
3. **Load**: The finalized clean dataset (`ready_for_power_bi.csv`) is automatically generated and fed into Power BI.

## 📊 Key Insights & Dashboard Features
- **Total Revenue**: The analyzed high-end UK segment generated **$995** in total sales.
- **Top Performer**: The **ASSORTED COLOUR BIRD ORNAMENT** was identified as the primary revenue driver, generating **$374.08** due to high order volume (32 units), proving that volume can outweigh premium pricing.
- **Interactive UI**: The dashboard features an active Slicer by `InvoiceNo`, allowing users to drill down into specific orders and see real-time chart updates.

## 📈 Dashboard Preview
![Dashboard Preview](dashboard.png)
