# Amazon India Sales & Business Performance Dashboard

**Tool Used:** LibreOffice Calc (Ubuntu 22.04) — Saved in `.xlsx` format  
**Project Type:** Sapphire IQ Business Intelligence Internship Project  

---

## 1. Project Overview

This project delivers an executive, interactive **Amazon India Sales & Business Performance Dashboard** designed for a non-technical business manager (Ravi) and submitted by Manoj as part of the Sapphire IQ internship. It consolidates overall revenue, profitability, monthly trends, category and product performance, order status & revenue loss (returns and cancellations), payment preferences, fulfillment channels, and state-wise geographic performance into a single, easy-to-read management view.

---

## 2. Dataset Description

- **Source File:** `data/Amazon_Sales_Data_India.xlsx` (preserved untouched, exact copy of `Amazon Sales Data India.xlsx`)
- **Cleaned File:** `data/cleaned_data.xlsx`
- **Size:** 10,000 records, 13 original columns (+ 6 derived columns in `cleaned_data.xlsx`)
- **Date Range:** `2024-01-01` to `2026-08-30` (32 months)
- **Granularity & Dimensions:**
  - **5 Categories:** Electronics & Mobiles, Home & Kitchen, Apparel & Fashion, Beauty & Personal Care, Pantry & Groceries
  - **25 Products** across the 5 categories
  - **10 Indian States:** Maharashtra, Karnataka, Delhi, Tamil Nadu, Uttar Pradesh, Telangana, West Bengal, Gujarat, Rajasthan, Kerala
  - **5 Payment Methods:** UPI, Credit/Debit Card, Cash on Delivery (COD), Net Banking, Amazon Pay Later
  - **3 Fulfillment Channels:** Amazon (FBA), Seller Flex, Merchant (FBM)
  - **4 Order Statuses:** Delivered, Shipped, Cancelled, Returned

---

## 3. Data Preparation

All data cleaning and validation checks were performed on a separate copy (`data/cleaned_data.xlsx`) without modifying `data/Amazon_Sales_Data_India.xlsx`:

- **Quality Checks Performed:**
  - **Missing Values:** 0 missing or blank values across all 130,000 cells.
  - **Duplicates:** 0 duplicate `Order_ID` values (10,000 unique orders) and 0 duplicate full rows.
  - **Date Validation:** All 10,000 `Order_Date` values are valid (`2024-01-01` to `2026-08-30`). In the original file, `Order_Date` was stored as text (`YYYY-MM-DD`); in `cleaned_data.xlsx`, it was parsed into true Excel/Calc Date serials (`YYYY-MM-DD`) while keeping every calendar date unchanged.
  - **Numerical Validation:** Verified `Quantity * Unit_Price_INR * (1 - Discount_Pct) = Total_Sales_INR` across all 10,000 rows (maximum rounding difference `₹0.005`, zero negative values).
- **Derived Fields Created:**
  - `Order_Year` (`=YEAR(B2)`)
  - `Order_Month_Num` (`=MONTH(B2)`)
  - `Month_Year` (`=TEXT(B2,"yyyy-mm")`)
  - `Profit_Margin_Pct` (`=IF(H2>0,I2/H2,0)`)
  - `Realized_Sales_INR` (`=IF(L2="Delivered",H2,0)`)
  - `Lost_Revenue_INR` (`=IF(OR(L2="Returned",L2="Cancelled"),H2,0)`)
- **Treatment of Cancelled and Returned Orders:**
  - In the raw dataset, **Cancelled** (500 orders, `₹76,88,159.19` / `₹0.77 Cr`) and **Returned** (485 orders, `₹79,60,583.45` / `₹0.80 Cr`) orders retain their gross order value in `Total_Sales_INR`, while `Profit_INR` is recorded as `₹0.00`.
  - Therefore, **Total Recorded Order Value** (`₹15.58 Cr`) reflects gross demand across all 10,000 orders, whereas **Delivered Sales** (`₹12.59 Cr`, 8,147 orders, `₹2.97 Cr` profit) represents realized revenue, **Shipped Sales** (`₹1.42 Cr`, 868 orders, `₹0.35 Cr` profit) represents in-transit revenue, and **Returned + Cancelled Sales** (`₹1.56 Cr`, 10.04% of gross order value) represents lost/at-risk revenue. Both figures are surfaced transparently on the dashboard.

---

## 4. KPI Definitions and Formulas

| KPI | Formula / Definition | Verified Value |
| :--- | :--- | :--- |
| **Total Sales (Recorded)** | `=SUM(Total_Sales_INR)` (dynamic `SUMIFS` on `Dashboard`) | **₹15.58 Cr** (`₹155,789,893.89`) |
| **Total Profit** | `=SUM(Profit_INR)` (dynamic `SUMIFS` on `Dashboard`) | **₹3.32 Cr** (`₹33,167,008.49`) |
| **Total Orders** | `=COUNT(Order_ID)` / `COUNT DISTINCT(Order_ID)` | **10,000** |
| **Total Units Sold** | `=SUM(Quantity)` | **24,926** |
| **Average Order Value (AOV)** | `=Total Sales / Total Orders` | **₹15,578.99** (`₹15,579`) |
| **Profit Margin %** | `=(Total Profit / Total Sales) * 100` | **21.29%** |
| **Return Rate %** | `=(Returned Orders / Total Orders) * 100` | **4.85%** (485 orders) |
| **Cancellation Rate %** | `=(Cancelled Orders / Total Orders) * 100` | **5.00%** (500 orders) |

---

## 5. Dashboard Preview

![Amazon India Sales & Business Performance Dashboard](screenshots/dashboard.png)

*Printable single-page PDF export:* [`screenshots/dashboard.pdf`](screenshots/dashboard.pdf)

---

## 6. Key Findings

1. **Electronics & Mobiles Dominates Revenue (79.32%):** Electronics & Mobiles generated **₹12.36 Cr** (`₹123,569,507.07`) in sales and **₹2.63 Cr** in profit across 3,045 orders, and all **Top 5 products** belong to this category led by **Laptop Backpack** (`₹2.65 Cr`) and **Power Bank 20000mAh** (`₹2.55 Cr`). By contrast, **Pantry & Groceries** contributed only **0.98%** (`₹0.15 Cr`) of sales despite having the highest profit margin (**21.59%**).
2. **Nearly 1 in 10 Orders Are Lost to Returns & Cancellations (9.85%):** Out of 10,000 orders, **485 were Returned (4.85%)** and **500 were Cancelled (5.00%)**, locking up **₹1.56 Cr (10.04% of gross order value)** with **₹0.00** realized profit. Only **81.47% of orders (8,147)** are Delivered (`₹12.59 Cr` sales, `₹2.97 Cr` profit), while **8.68% (868)** are in Shipped status (`₹1.42 Cr` sales).
3. **UPI & Amazon FBA Are the Primary Operational Engines:** **UPI** is the #1 payment method, accounting for **50.40% of sales (`₹7.85 Cr`)** and **49.72% of orders (4,972)**, followed by Credit/Debit Card (`19.94%`, `₹3.11 Cr`) and COD (`14.83%`, `₹2.31 Cr`). On fulfillment, **Amazon (FBA)** drives **69.02% of sales (`₹10.75 Cr`)** and **70.54% of orders (7,054)**.
4. **Geographic Concentration in Top 3 States (49.00%):** **Maharashtra (`₹2.96 Cr`, 18.97%)**, **Karnataka (`₹2.44 Cr`, 15.67%)**, and **Delhi (`₹2.24 Cr`, 14.35%)** together generate **49.00% (`₹7.63 Cr`)** of all sales. Adding Tamil Nadu (`₹1.79 Cr`) and Uttar Pradesh (`₹1.41 Cr`), the **Top 5 states account for 69.56%** of total revenue.
5. **Monthly Performance Peak vs. Trough:** Across the 32-month window, **July 2026** was the strongest month (**₹0.64 Cr** / `₹64,43,679.00` sales, `₹13,29,442.03` profit, 374 orders), while **April 2025** was the weakest (**₹0.39 Cr** / `₹38,89,801.47` sales, `₹8,66,003.41` profit, 280 orders).

---

## 7. Business Recommendations

1. **Reduce Electronics & Apparel Return/Cancellation Leakage (`₹1.56 Cr` Opportunity):** Electronics & Mobiles recorded **164 returns and 136 cancellations**, and Apparel & Fashion recorded **110 returns and 148 cancellations** (highest cancellation count). Introducing pre-dispatch size/fit guides for Apparel and stricter quality/compatibility checks for Electronics can recover a meaningful share of the `₹1.56 Cr` lost order value.
2. **Diversify Beyond High-Ticket Electronics & Expand Tier-2 State Reach:** With **79.32%** of revenue concentrated in Electronics & Mobiles and **49.00%** in Maharashtra, Karnataka, and Delhi, Amazon India can run targeted cross-sell bundles (e.g., Home & Kitchen and Pantry & Groceries subscriptions) and regional promotions in lower-penetrated states like **Gujarat (`6.01%`)**, **Rajasthan (`4.25%`)**, and **Kerala (`4.24%`)**.
3. **Incentivize UPI & Migrate Merchant (FBM) Sellers to Amazon FBA:** Because **UPI** already handles **50.40%** of sales with lower failure/COD-return friction and **FBA** handles **69.02%** of sales reliably, offering instant UPI cashback/checkout nudges and onboarding high-volume FBM sellers (`10.95%` of sales) onto FBA/Seller Flex can improve delivery speed and margins.

---

## 8. How to Use the Dashboard

1. Open `dashboard/Amazon_India_Dashboard.xlsx` in **LibreOffice Calc** (or Microsoft Excel).
2. Navigate to the **`Dashboard`** tab.
3. Use the **7 interactive dropdown filters** in Row 5 (`Month-Year`, `Category`, `Product`, `Order Status`, `Payment Method`, `Fulfillment`, `Ship State`) to slice the data. Select `"All"` to reset any filter.
4. All **6 KPI cards** and **all 8 charts** update automatically via dynamic `SUMIFS`/`COUNTIFS` formulas on the `Calculations` sheet.
5. Explore the **`Pivot_Tables`** sheet for multi-dimensional DataPilot summaries (including the Category × Order Status matrix) and **`Cleaned_Data`** for row-level AutoFilter inspection.

---

## 9. Project Limitations

- **No Customer-Level IDs:** The dataset does not contain `Customer_ID`, so repeat purchase rate, customer lifetime value (CLV), and cohort retention cannot be measured.
- **No Return Reason or Cost Breakdown:** Returned and cancelled orders show `Profit_INR = 0`, but reverse-logistics costs and specific return reasons (damaged, wrong item, buyer remorse) are not recorded.
- **Partial 2026 Year:** Data for 2026 covers January through August (`2026-08-30`), so full-year 2026 comparisons should be interpreted on a run-rate basis.

---

## 10. Tools and Technologies Used

- **LibreOffice Calc 7.3.7.2 (Ubuntu 22.04):** Pivot Tables (DataPilot), dynamic spreadsheet formulas (`SUMIFS`, `COUNTIFS`, `LARGE`, `INDEX`, `MATCH`, `IF`, `TEXT`), Data Validity dropdown filters, Charts (Line, Doughnut, Bar, Column), and PDF export.
- **File Format:** OpenXML Spreadsheet (`.xlsx`) for cross-compatibility with LibreOffice Calc and Microsoft Excel.
- **Python 3 (Standard Library & PyUNO) + `pdftoppm`:** Data quality auditing, numerical reconciliation, automated UNO workbook construction, and high-resolution PNG rendering.
