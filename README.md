# Flight Punctuality Data Warehouse 🚀✈️

This project demonstrates the design and implementation of a **data warehouse** to analyze flight punctuality across UK airports for 2023 and 2024.  
It includes a **Star Schema design**, SQL scripts for schema creation, ETL steps for data loading, and Tableau dashboards for visualization.

---

## 📌 Features
- **Star Schema Design**
  - Fact table: FlightPunctualityFact
  - Dimensions: Date, Airport, Airline, Destination, Flight Type
- **SQL Scripts**
  - CREATE TABLE statements
  - Data transformation & loading steps
- **ETL Workflow**
  - Data staging
  - Cleaning and transformations
- **Visual Analytics (Tableau)**
  - Heat Map of average delays by airport
  - Monthly Flights vs Cancellations
  - Line chart: Average delays over time
  - Stacked Bar: Delay intervals distribution

---

## 📂 Project Structure
```
/flight-punctuality-data-warehouse
   ├── README.md   ← Project overview
   ├── docs/
   │     └── Flight_Punctuality_Report.docx   ← Full coursework report
   ├── sql/
   │     ├── 01_schema.sql   ← CREATE TABLE statements
   │     ├── 02_insert_dim.sql   ← Insert scripts for dimensions
   │     ├── 03_insert_fact.sql  ← Insert scripts for fact table
   └── screenshots/
         ├── star-schema.png
         ├── tableau-heatmap.png
         ├── tableau-trend.png
         └── tableau-stackedbar.png
```

---

## 🚀 How It Works
1. Raw flight punctuality CSV files (2023–2024) were merged into a **staging table**.  
2. Data was cleaned and transformed into **dimension** and **fact** tables.  
3. SQL scripts establish relationships via surrogate keys & foreign keys.  
4. Tableau dashboards connect to the warehouse to provide real-time visual insights.

---

## 🎯 Purpose
This project was implemented as part of an **MSc Databases & Data Management module (CI7320)**  
to demonstrate how a data warehouse can be used to **analyze flight punctuality, delays, and cancellations** for strategic insights.  

---
Star Schema Diagram:
<img width="940" height="706" alt="image" src="https://github.com/user-attachments/assets/d23ae7f8-8dee-42d7-bb74-edbe6bffe1ba" />


✅ This repo showcases both **technical SQL implementation** and **BI/Analytics deliverables**.
