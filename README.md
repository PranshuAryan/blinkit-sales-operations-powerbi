# Blinkit Sales, Delivery & Customer Feedback Analytics (Power BI)

An end-to-end interactive **Power BI** dashboard designed to evaluate Blinkit's top-line revenue performance, customer segmentation, delivery SLA bottlenecks, and multi-channel customer sentiment across ~5,000 retail orders.

![Executive Overview](screenshots/executive_overview.png)
![Delivery & Feedback Deep Dive](screenshots/delivery_deep_dive.png)

---

## Business Questions Addressed

1. **Sales & Basket Performance:** How are total revenue, order volume, and average order value (AOV) trending over time?
2. **Revenue Concentration:** Which product categories and customer segments drive the largest share of top-line sales?
3. **Delivery SLA & Delay Severity:** What share of orders miss on-time delivery targets, and how severe are the resulting delays?
4. **Geographic Operational Bottlenecks:** Which cities experience the highest late-delivery rates?
5. **Customer Satisfaction & Friction Drivers:** How satisfied are customers overall, and which service areas generate the most negative feedback?

---

## Data Model & Technical Architecture

### Star Schema Design
Raw CSV datasets were cleaned in **Power Query** and modeled into a relational **Star Schema** separating transactional facts from descriptive dimensions:
- **Fact Tables:** `Fact_Orders`, `Fact_OrderItems`, `Fact_Feedback`
- **Dimension Tables:** `Dim_Date`, `Dim_Customers`, `Dim_Products`
- **Measures Table:** Dedicated `_Measures` container for centralized DAX KPIs

### Custom Date Intelligence & Sorting
Built a dynamic DAX calendar table (`Dim_Date`) spanning the full order history (`Mar 2023 – Nov 2024`) with numeric sort keys (`YearMonth` and `Month Number`) bound via **Sort by column** so text labels (`Month Year`, `Month Name`) render chronologically across trend lines and slicers:

```dax
YearMonth = YEAR(Dim_Date[Date]) * 100 + MONTH(Dim_Date[Date])
