# Smartphone Sales Analytics Dashboard (Power BI)

End-to-end **Power BI** business intelligence project analyzing **Smartphone Sales Performance**, revenue trends, brand/model demand, regional/channel distribution, and pricing/profitability insights.

---

## Dashboard Previews

### Page 1: Executive Sales Overview
![Executive Sales Overview](./images/sales_overview.png)

### Page 2: Brand & Model Performance
![Brand & Model Performance](./images/sales_by_brand.png)

### Page 3: Multi Option Selection
![Regional & Channel Trends](./images/sales_by_multiple_choice.png)


---

## Key KPIs & DAX Measures
* **Total Revenue:** `SUM(Smartphone_Sales[net_revenue])`
* **Total Units Sold:** `SUM(Smartphone_Sales[units_sold])`
* **Average Selling Price (ASP):** `DIVIDE([Total Revenue], [Total Units Sold], 0)`
* **Total Profit / Gross Margin:** `SUM(Smartphone_Sales[profit_amount])`
* **Profit Margin (%):** `DIVIDE([Total Profit], [Total Revenue], 0)`
* **Average Discount (%):** `AVERAGE(Smartphone_Sales[discount_pct])`

---

## Key Business Insights Covered
* **Revenue & Volume Trends:** Track monthly/quarterly sales growth, peak festival/sale periods, and seasonal demand shifts.
* **Brand & Segment Mix:** Compare top smartphone brands, price tiers (Budget, Mid-Range, Flagship), and storage/RAM variants.
* **Channel & Region Breakdown:** Contrast online marketplaces vs. offline retail stores across cities and regions.
* **Pricing & Discount Impact:** Identify high-revenue models that suffer from heavy discounting or lower margins.

---

## Repository Structure
* `Smartphone_Sales_Dashboard.pbix` — Interactive Power BI report file.
* `data/smartphone_sales_data.csv` — Sales dataset used in the model.
* `images/` — Dashboard screenshots embedded in this `README.md`.
* `README.md` — Project documentation and preview guide.

---

## How to Run Locally
1. Clone or download this repository.
2. Open `Smartphone_Sales_Dashboard.pbix` in **Power BI Desktop**.
3. If the data source path needs updating, go to **Home -> Transform data -> Data source settings -> Change Source** and point to `data/smartphone_sales_data.csv`, then click **Close & Apply**.