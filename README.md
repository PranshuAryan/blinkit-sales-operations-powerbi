# Blinkit Sales, Delivery & Customer Feedback Analytics (Power BI)

## Project Overview
An interactive two-page Power BI dashboard built to evaluate Blinkit's top-line sales performance, regional demand, delivery SLA bottlenecks, and customer sentiment.

![Executive Overview](screenshots/executive_overview.png)
![Delivery & Feedback Deep Dive](screenshots/delivery_deep_dive.png)

## 5 Business Questions Answered
1. **Sales & Basket Performance:** How are total revenue, order volume, and average order value (AOV) trending over time?
2. **Revenue Concentration:** Which product categories and customer segments generate the highest share of sales?
3. **Delivery SLA & Delay Severity:** What percentage of orders miss on-time delivery targets, and how severe are the delays?
4. **Geographic Bottlenecks:** Which cities experience the highest late-delivery rates?
5. **Customer Satisfaction Drivers:** How satisfied are customers overall, and which operational areas drive negative feedback?

## Data Modeling & DAX Architecture
- **Star Schema:** Structured raw CSV exports into three fact tables (`Fact_Orders`, `Fact_OrderItems`, `Fact_Feedback`) linked to three dimension tables (`Dim_Date`, `Dim_Customers`, `Dim_Products`) via active one-to-many (`1:*`) and `1:1` relationships.
- **Custom Date Intelligence:** Engineered a DAX `Dim_Date` calendar table with numeric sort keys (`YearMonth`, `Month Number`) to enforce chronological sorting across trend lines and dropdown slicers.
- **Core Measures (`_Measures`):**
  - `Total Revenue`, `Total Orders`, `Average Order Value`
  - `Late Delivery %`, `Avg Delivery Time (Mins)`
  - `Avg Rating`, `Negative Feedback %`
- **Interactive UX:** Built synchronized top-bar slicers (`Year`, `Month Name`, `Area`), Top-N filtering, status-based traffic-light color coding, and a two-page **Page Navigator**.

## Key Insights & Recommendations
1. **Top-Line Revenue & Customer Mix:** Blinkit generated **₹4.97M** in revenue across **~5,000 orders** (**₹994.48 AOV**), led by repeat orders from **Regular (27.34%)** and **Premium (25.54%)** customer segments.
2. **High-Velocity Categories:** **Dairy & Breakfast** (~₹0.64M) and **Pharmacy** (~₹0.59M) rank as the top revenue categories, making stock availability in daily essentials critical to protecting sales.
3. **Delivery SLA Breakdown:** **30.6%** of orders arrive late (~20.6% *Slightly Delayed* averaging **10.52 mins** late; ~10.0% *Significantly Delayed* averaging **22.84 mins** late), bringing overall average delay to **4.44 minutes**.
4. **Geographic Delay Hotspots:** Late deliveries cluster heavily in specific cities—led by **Rourkela (100.0%)**, **Raipur (80.0%)**, **Jalandhar (75.0%)**, and **Phusro (75.0%)**—indicating localized dark-store dispatch or rider capacity gaps.
5. **Multi-Channel Customer Friction:** **Negative Feedback % stands at 32.8%** (overall rating **3.34 / 5**), distributed evenly across **Product Quality**, **Customer Service**, **Delivery**, and **App Experience** (~400 negative reviews each)—showing that lifting retention requires paired improvements in dispatch speed, quality checks, and support resolution.

## Repository Structure
- `/raw_data` — Source CSV files
- `/pbix` — Completed Power BI Desktop report (`.pbix`)
- `/screenshots` — Dashboard exports (`executive_overview.png`, `delivery_deep_dive.png`)
