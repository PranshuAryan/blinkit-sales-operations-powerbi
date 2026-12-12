# Blinkit Sales, Delivery & Customer Feedback Analytics (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-0C831F?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## Project Overview
An end-to-end, two-page interactive **Power BI** analytics solution built on Blinkit retail operations data (~5,000 orders across March 2023 – November 2024). The report bridges executive sales tracking with root-cause operational diagnostics—connecting top-line revenue, category velocity, and customer segmentation with delivery SLA compliance, city-level bottlenecks, and multi-channel customer feedback.

### Dashboard Previews

#### Page 1: Executive Sales & Operations Overview
![Executive Overview](screenshots/executive_overview.png)

#### Page 2: Delivery & Feedback Deep Dive
![Delivery & Feedback Deep Dive](screenshots/delivery_deep_dive.png)

---

## 5 Business Questions Answered

1. **Sales & Basket Performance (Page 1):** How are total revenue, order volume, and average order value (AOV) trending over time?
2. **Revenue Concentration (Page 1):** Which product categories and customer segments generate the highest share of top-line sales?
3. **Delivery SLA & Delay Severity (Page 2):** What percentage of orders miss on-time delivery targets, and how severe are the resulting delays?
4. **Geographic Operational Bottlenecks (Page 2):** Which cities experience the highest late-delivery rates?
5. **Customer Satisfaction & Friction Drivers (Pages 1 & 2):** How satisfied are customers overall, and which service areas drive negative feedback?

---

## Data Modeling & ETL Architecture

### 1. Power Query (ETL) Preparation
- **Schema Normalization:** Cleaned and transformed raw transactional CSV exports into distinct **Fact** and **Dimension** tables to eliminate redundancy and improve query performance.
- **Data Type & Date Standardization:** Cast currency, duration, rating, and ID fields to proper numeric/text types, and extracted `Order_Date_Only` from order timestamps to establish a clean relationship with the date dimension.
- **Data Integrity Checks:** Verified primary/foreign keys (`order_id`, `customer_id`, `product_id`, `feedback_id`) and standardized categorical labels across `delivery_status` and `sentiment`.

### 2. Star Schema Design
The data model follows a **Star Schema** pattern with a dedicated `_Measures` container for centralized DAX calculations:

```text
                        ┌─────────────────┐
                        │    Dim_Date     │
                        │     (Date)      │
                        └────────┬────────┘
                                 │ 1:*
┌─────────────────┐     ┌────────▼────────┐     ┌─────────────────┐
│  Dim_Customers  │ 1:* │   Fact_Orders   │ 1:1 │  Fact_Feedback  │
│  (customer_id)  ├────►│   (order_id)    │◄───►│   (order_id)    │
└─────────────────┘     └────────┬────────┘     └─────────────────┘
                                 │ 1:*
                        ┌────────▼────────┐     ┌─────────────────┐
                        │ Fact_OrderItems │ *:1 │  Dim_Products   │
                        │ (order_item_id) │◄────┤  (product_id)   │
                        └─────────────────┘     └─────────────────┘
```

### 3. Custom Date Intelligence & Chronological Sorting
Engineered a dynamic DAX calendar table (`Dim_Date`) with integer sort keys (`YearMonth` and `Month Number`) bound via **Sort by column** so text labels (`Month Year`, `Month Name`) display in true calendar sequence rather than alphabetical or value-sorted order:

```dax
Dim_Date = 
ADDCOLUMNS(
    CALENDAR(MIN(Fact_Orders[Order_Date_Only]), MAX(Fact_Orders[Order_Date_Only])),
    "Year", YEAR([Date]),
    "Quarter", "Q" & FORMAT([Date], "Q"),
    "Month Number", MONTH([Date]),
    "Month Name", FORMAT([Date], "MMM"),
    "Month Year", FORMAT([Date], "MMM YYYY"),
    "Day of Week", FORMAT([Date], "ddd"),
    "Day Number", WEEKDAY([Date], 2),
    "YearMonth", YEAR([Date]) * 100 + MONTH([Date])
)
```

### 4. Core DAX Measures (`_Measures`)

```dax
Total Orders = DISTINCTCOUNT(Fact_Orders[order_id])

Average Order Value = DIVIDE([Total Revenue], [Total Orders])

Late Delivery % = 
DIVIDE(
    CALCULATE(
        COUNT(Fact_Orders[order_id]),
        Fact_Orders[delivery_status] <> "On Time"
    ),
    COUNT(Fact_Orders[order_id])
)

Avg Delivery Time (Mins) = AVERAGE(Fact_Orders[delivery_time_minutes])

Avg Rating = AVERAGE(Fact_Feedback[rating])

Negative Feedback % = 
DIVIDE(
    CALCULATE(
        COUNT(Fact_Feedback[feedback_id]),
        Fact_Feedback[sentiment] = "Negative"
    ),
    COUNT(Fact_Feedback[feedback_id])
)
```

---

## Dashboard UX & Design System

- **Brand-Aligned Visual Hierarchy:** Styled around Blinkit's brand identity using **Blinkit Green (`#0C831F`)** for healthy performance, **Blinkit Yellow (`#F8CB46`)** for headers, active navigation states, and moderate warnings, and **Alert Red (`#D9381E`)** for critical SLA breaches and negative sentiment.
- **Unified Top Navigation Bar:** Synchronized dropdown slicers (**`Year`**, **`Month Name`**, **`Area`**) and a custom **Page Navigator** (`Executive Overview` | `Delivery & Feedback Deep Dive`) persisted across both report pages for seamless cross-filtering.
- **Focused Visual Selection:** Combined KPI summary cards, chronological trend lines, Top-N ranked bar charts, donut segment breakdowns, and stacked sentiment bars with direct data labels to minimize cognitive load.

---

## Key Insights & Actionable Recommendations

| Analytical Pillar | Key Metrics & Findings | Strategic Recommendation |
| :--- | :--- | :--- |
| **1. Revenue & Basket Performance** | Blinkit generated **₹4.97M** in revenue across **~5,000 orders** (**₹994.48 AOV**), maintaining consistent monthly sales from April 2023 through October 2024 before tapering in November 2024. | Introduce threshold-based cart incentives (e.g., free priority delivery above ₹1,000) to protect and lift average basket value. |
| **2. Category & Customer Concentration** | **Regular (₹1.36M / 27.34%)** and **Premium (₹1.27M / 25.54%)** segments drive **52.88%** of total revenue. **Dairy & Breakfast (~₹0.64M)** and **Pharmacy (~₹0.59M)** lead category sales, while **Orai**, **Deoghar**, and **Gandhinagar** top order volume. | Prioritize dark-store safety stock in daily essentials and pharmacy SKUs, and launch targeted retention perks for **Inactive (23.91%)** and **New (23.22%)** users. |
| **3. Delivery SLA & Delay Severity** | **30.6%** of orders miss on-time delivery targets (~3,470 *On Time* vs. ~1,030 *Slightly Delayed* and ~500 *Significantly Delayed*). While *On Time* deliveries average **0.01 mins** delay, *Slightly Delayed* orders average **10.52 mins** and *Significantly Delayed* orders escalate to **22.84 mins** (network average: **4.44 mins**). | Trigger automated dark-store dispatch alerts at the 8-minute mark to prevent slightly delayed orders from breaching the 15-minute severe delay threshold. |
| **4. Geographic Bottlenecks** | Late deliveries are heavily concentrated in specific regional hubs—led by **Rourkela (100.0%)**, **Raipur (80.0%)**, **Jalandhar (75.0%)**, **Phusro (75.0%)**, and **Kolhapur (72.7%)**. | Conduct targeted dark-store picking audits and peak-hour rider reallocation in top-delay cities rather than applying uniform network-wide interventions. |
| **5. Customer Satisfaction Drivers** | Overall customer rating averages **3.34 / 5** with a **32.8% Negative Feedback** rate. Star ratings remain flat at **~3.34** across all delivery statuses, and negative reviews (~400 per category) are distributed almost evenly across **Product Quality**, **Customer Service**, **Delivery**, and **App Experience**. | Pair last-mile dispatch improvements with stricter cold-chain/packaging quality checks and faster in-app support ticket resolution. |

---

## Repository Structure

```text
blinkit-sales-operations-powerbi/
├── raw_data/          # Source CSV datasets (orders, order items, products, customers, feedback)
├── pbix/              # Completed Power BI Desktop report (.pbix)
├── screenshots/       # High-resolution dashboard exports (executive_overview.png, delivery_deep_dive.png)
└── README.md          # End-to-end project documentation, data model, DAX, and insights
```

## How to Run Locally
1. Clone or download this repository to your local machine.
2. Open the `.pbix` file inside the `/pbix` folder using **Microsoft Power BI Desktop**.
3. Use the top-bar slicers (**Year**, **Month Name**, **Area**) or **Ctrl + Click** the **Page Navigator** buttons to explore both report pages interactively.
