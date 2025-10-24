# Swift Logistics Shipment Analysis

## 1️⃣ Project Overview
This project analyzes Swift Logistics shipment data to **extract key delivery metrics and generate actionable business insights**. The goal is to **reduce delivery times, optimize courier operations, and improve customer satisfaction**.

---

## 2️⃣ Data Processing & Metrics
- Flattened shipments data to have **one row per shipment**.  
- Converted all timestamps to **IST** and calculated delivery metrics.  
- Key metrics computed:  
  - **Days Taken** (float & integer)  
  - **Number of Delivery Attempts**  
- Generated **summary statistics** and visualizations for better insights.

---

## 3️⃣ Key Business Insights & Recommendations

| Area | Observation | Recommendation | Potential Business Impact |
|------|------------|----------------|--------------------------|
| Payment Type | COD deliveries are ~1.3 days slower than prepaid | Encourage prepaid orders via discounts or wallet payments | Faster cash flow, reduce cash handling delays, ~10–15% faster deliveries possible |
| Pickup City | Hubs like Bangalore & Pune show higher avg delivery days | Optimize staffing, route planning, or courier allocation | Reduce bottlenecks, ~5–10% improvement in on-time pickups |
| Drop City | Remote or southern regions slower by ~1–2 days | Add regional hubs or partner with local couriers | Shorten delivery times, improve customer satisfaction, lower complaints |
| Shipment Weight | Heavy parcels (>8kg) take nearly twice as long | Use specialized heavy-load carriers | Ensure heavy shipments are faster, prevent delays impacting 10–15% of shipments |
| Monthly Trend | Delivery spikes during festival months (Oct–Nov) | Pre-plan capacity & staffing for high-demand periods | Avoid delays during peak, maintain SLA compliance |
| Courier Partner | Some partners consistently slower | Reassign shipments to faster partners or renegotiate SLAs | Improve avg delivery performance by 5–10%, reduce failed deliveries |

---

## 4️⃣ Visualizations
1. **Average Delivery Days by Payment Type**  
2. **Average Delivery Days by Pickup City**  
3. **Average Delivery Days by Drop City**  
4. **Shipment Weight vs Delivery Days (Scatter Plot)**  
5. **Delivery Time Trend Over Months**  
6. **Delivery Success Rate by Courier Partner**  

> All plots help **identify bottlenecks, optimize resources, and track KPI improvements**.

---

## 5️⃣ Files / Outputs
- `flattened_shipments.csv` – Clean, structured shipment dataset  
- `summary_stats.csv` – Summary metrics including mean, median, mode, counts  
- `shipment_analysis.ipynb` – Jupyter Notebook with **full data processing, analysis & visualizations**  

---

## 6️⃣ Business Value
- Identifies **operational bottlenecks** at hubs, regions, or courier partners.  
- Helps optimize **staffing, routing, and parcel handling**.  
- Supports **decision-making for logistics planning and SLA improvements**.  
- Reduces **average delivery times**, improves on-time delivery %, and enhances **customer satisfaction**.

---
