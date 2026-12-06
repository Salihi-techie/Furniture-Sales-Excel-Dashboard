# 📊 Furniture Sales & Logistics Performance Dashboard

![Dashboard Preview](Dashboard_Screenshot.png)

## 📌 Executive Summary & Business Problem
While retail furniture revenue is growing steadily, net profitability has experienced a sharp year-over-year decline. This project provides an interactive **Microsoft Excel** business intelligence solution designed to uncover the operational drivers behind top-line growth, sub-category revenue performance, shipping mode delays, and geographic sales concentration across U.S. regions and customer segments.

---

## 🎯 Key Performance Indicators (KPIs)

| Metric | Performance | YoY Change | Analytical Takeaway |
| :--- | :---: | :---: | :--- |
| **Total Sales** | **$742.0K** | **+11% YoY** | Strong top-line commercial demand across furniture categories. |
| **Total Profit** | **$18.5K** | **-57% YoY** | Severe margin compression (~2.49% net margin) despite revenue growth. |
| **Total Quantity** | **8.0K Units** | **+8% YoY** | Steady unit volume growth confirming sustained customer demand. |

---

## 🔍 Deep-Dive Data Insights

### 1. Top-Line Growth vs. Margin Erosion
* Although **Sales (+11% YoY)** and **Quantity (+8% YoY)** increased, **Profit dropped by -57% YoY** ($18.5K).
* This divergence signals underlying margin leakage—likely driven by heavy promotional discounting or high freight costs on bulky furniture items.

### 2. Seasonality & Monthly Sales Trajectory
* Sales remain relatively flat across Q1 and Q2, dipping in **February** and **August** before surging sharply in **September**.
* **December** marks the annual peak at **$121,818**, capping off a strong Q4 holiday buying cycle.

### 3. Sub-Category Revenue Concentration
* **Chairs ($328.4K)** and **Tables ($207.0K)** account for **72.2%** of total furniture revenue ($535.4K combined).
* **Bookcases ($114.9K)** and **Furnishings ($91.7K)** make up the remaining 27.8%.

### 4. Shipping Modes & Delivery Lead Times
* **Standard Class** dominates order fulfillment at **59%**, followed by **First Class (20%)**, **Second Class (15%)**, and **Same Day (6%)**.
* **50% of all orders** are delivered within a **4-to-5-day window** (**28%** in 4 days; **22%** in 5 days), while **15%** arrive in 2 days and **9%** in 3 days.

### 5. Geographic & City-Level Performance
* Revenue is heavily concentrated along the **West Coast** (California, Washington) and the **Northeast** (New York, Pennsylvania).
* **Top 5 Performing Cities:**
  1. **New York City:** $75.7K
  2. **Los Angeles:** $54.0K
  3. **Seattle:** $41.0K
  4. **Philadelphia:** $36.5K
  5. **San Francisco:** $36.4K

---

## 💡 Strategic Recommendations

1. **Audit Pricing & Freight Economics on Heavy Sub-Categories:**
   * Conduct a unit-economics review on **Tables** and **Chairs** to identify discount thresholds and shipping subsidies responsible for the **-57% YoY** profit drop. Implement minimum order values or regional freight surcharges for bulky shipments.
2. **Optimize Q4 Inventory & Fulfillment Capacity:**
   * Increase stock allocation for **Chairs** and **Tables** in major metropolitan hubs (**New York City**, **Los Angeles**, **Seattle**) ahead of the **September–December** surge to prevent stockouts and expedite order processing.
3. **Segment & Regional Margin Drill-Down:**
   * Utilize the dashboard's interactive **Region** (`Central`, `East`, `South`, `West`) and **Segment** (`Consumer`, `Corporate`, `Home Office`) slicers to isolate specific underperforming market combinations and restructure local promotional strategies.

---

## 🛠️ Tools & Technical Workflow

* **Excel Power Query:** Imported raw transactional records, standardized data types, handled missing values, extracted date attributes (Month/Year), and filtered furniture category records.
* **Pivot Tables & Analytical Formulas:** Built dynamic summary aggregations for YoY comparisons, category rankings, shipping mode distributions, and delivery day frequencies.
* **Dashboard Design & Visualization:**
  * Custom KPI cards with YoY variance indicators.
  * Interactive **Region** and **Segment** slicers connected across all visuals.
  * Donut chart (Shipping Mode), dotted trend line (Monthly Sales), lollipop chart (Delivery Duration in days), horizontal bar charts (Sub-Categories & Top Cities), and Bing Filled Map (Regional Sales).

---

## 🚀 How to Use This Workbook
1. Download `Furniture_Sales_Dashboard.xlsx` from this repository.
2. Open the file in **Microsoft Excel** (2016 or later recommended for Map chart and Power Query compatibility).
3. Click **Enable Content** if prompted, then use the **Region** and **Segment** slicers at the top of the dashboard to dynamically filter all KPIs and charts.

---

## 👤 Author
**Muhammad Kamal Ahmad**  
Data Analyst | Excel • Power Query • SQL • Power BI • Python
