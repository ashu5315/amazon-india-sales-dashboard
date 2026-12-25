# Amazon India Sales Dashboard

**Student:** Ashutosh Jangid | **Tool used:** Power BI Desktop

## 1. Project overview
This dashboard gives Manoj a clear, non-technical summary of Amazon India sales performance to present to his manager, Ravi. It brings overall revenue, profitability, category and product drivers, order status losses, payment modes, fulfilment channels, and state-wise demand together in one interactive 4-page report. The goal is to help Ravi monitor performance, spot revenue leakage, and make decisions without reading raw spreadsheets.

## 2. Dataset
The source dataset (`data/Amazon_Sales_Data_India.xlsx`, sheet `Sheet1`) contains **10,000 rows** and **13 columns**, covering **32 months** from **1 January 2024 to 30 August 2026**. It tracks orders across **5 categories**, **25 products**, **5 payment methods**, **3 fulfilment methods**, **4 order statuses**, and **10 Indian states**.

Brief requirements covered across the 4 report pages:
- **Page 1 (`Overview`):** Total Sales, Total Profit, Total Orders, Total Units Sold, Average Order Value, Profit Margin %, and Monthly Sales & Profit Trend.
- **Page 2 (`Category & Product`):** Category-wise Sales, Category-wise Profit, Category-wise Units Sold, and Top 10 Products by Sales.
- **Page 3 (`Order Status`):** Delivered, Shipped, Returned, and Cancelled Orders, Return Rate %, Cancellation Rate %, Revenue Lost, and Category-wise Returns & Cancellations.
- **Page 4 (`Payment & Geography`):** Sales & Profit by Payment Method, Sales & Profit by Fulfillment Method, and State-wise Sales, Profit, and Orders.

*(Note: All currency values in the source file are in INR. Power BI visuals display millions `M`, where `10M = ₹1 Cr` — for example, `155.79M = ₹15.58 Cr` and `33.17M = ₹3.32 Cr`.)*

## 3. Data preparation
- **Checks done:** Verified in Power Query and Python that there are **0 missing/null values**, **0 duplicate rows**, **0 extra whitespace issues**, and **10,000 unique `Order_ID` values**. Verified that `Total_Sales_INR` matches `Quantity × Unit_Price_INR × (1 - Discount_Pct)` across all rows (max rounding difference `₹0.005`).
- **Date handling:** Kept the original `Order_Date` values intact (`2024-01-01` to `2026-08-30`) without editing the raw Excel file copy. In Power Query, converted `Order_Date` from text (`ABC`) to `Date` data type and used the Year-Month hierarchy (removing `Quarter` and `Day`) so monthly trends sort chronologically instead of alphabetically.
- **Fields/measures created:** Built linked DAX measures (listed below) rather than static typed values so every KPI updates dynamically with slicers.
- **How cancelled and returned orders were treated:** Cancelled (`500` orders, `₹76.88 Lakh`) and Returned (`485` orders, `₹79.61 Lakh`) orders have `₹0` recorded in `Profit_INR`, while their gross sales value still appears in `Total_Sales_INR`. Instead of deleting these rows, I retained them to show both total order value (**₹15.58 Cr** / `155.79M`, **21.29%** margin) and **Revenue Lost** (**₹1.56 Cr** / `15.65M`, **10.04%** of total sales). On active (`Delivered` + `Shipped`) sales of **₹14.01 Cr**, profit margin is **23.67%**.

## 4. KPI definitions
All KPI cards use linked DAX measures inside Power BI (table name `Sheet1`):

- `Total Sales` = `SUM(Sheet1[Total_Sales_INR])` → **₹15.58 Cr** (`155.79M`, exact `₹155,789,893.89`)
- `Total Profit` = `SUM(Sheet1[Profit_INR])` → **₹3.32 Cr** (`33.17M`, exact `₹33,167,008.49`)
- `Total Orders` = `DISTINCTCOUNT(Sheet1[Order_ID])` → **10,000**
- `Total Units Sold` = `SUM(Sheet1[Quantity])` → **24,926**
- `Average Order Value` = `DIVIDE(SUM(Sheet1[Total_Sales_INR]), DISTINCTCOUNT(Sheet1[Order_ID]), 0)` → **₹15,578.99**
- `Profit Margin %` = `DIVIDE(SUM(Sheet1[Profit_INR]), SUM(Sheet1[Total_Sales_INR]), 0)` → **21.29%** (Percentage, 2 decimals)
- `Delivered Orders` = `CALCULATE(DISTINCTCOUNT(Sheet1[Order_ID]), Sheet1[Order_Status] = "Delivered")` → **8,147**
- `Shipped Orders` = `CALCULATE(DISTINCTCOUNT(Sheet1[Order_ID]), Sheet1[Order_Status] = "Shipped")` → **868**
- `Returned Orders` = `CALCULATE(DISTINCTCOUNT(Sheet1[Order_ID]), Sheet1[Order_Status] = "Returned")` → **485**
- `Cancelled Orders` = `CALCULATE(DISTINCTCOUNT(Sheet1[Order_ID]), Sheet1[Order_Status] = "Cancelled")` → **500**
- `Return Rate %` = `DIVIDE(CALCULATE(DISTINCTCOUNT(Sheet1[Order_ID]), Sheet1[Order_Status] = "Returned"), DISTINCTCOUNT(Sheet1[Order_ID]), 0)` → **4.85%**
- `Cancellation Rate %` = `DIVIDE(CALCULATE(DISTINCTCOUNT(Sheet1[Order_ID]), Sheet1[Order_Status] = "Cancelled"), DISTINCTCOUNT(Sheet1[Order_ID]), 0)` → **5.00%**
- `Revenue Lost` = `CALCULATE(SUM(Sheet1[Total_Sales_INR]), Sheet1[Order_Status] IN {"Returned", "Cancelled"})` → **₹1.56 Cr** (`15.65M`, exact `₹15,648,742.64`)

## 5. Dashboard preview
Full 4-page PDF export (viewable without Power BI): [`screenshots/dashboard.pdf`](screenshots/dashboard.pdf)

### Page 1 — Overall Sales & Profit Performance
![Overview Dashboard](screenshots/dashboard.png)

### Page 2 — Category & Product Performance
![Category and Product Performance](screenshots/page2_category_product.png)

### Page 3 — Order Status & Revenue Loss
![Order Status and Revenue Loss](screenshots/page3_order_status.png)

### Page 4 — Payment, Fulfillment & Geographic Performance
![Payment, Fulfillment and Geographic Performance](screenshots/page4_payment_geography.png)

## 6. Key findings
1. **Rising monthly sales run-rate in 2026:** Monthly average sales increased from **₹47.51 Lakh** (`4.75M`) in 2024 and **₹47.86 Lakh** (`4.79M`) in 2025 to **₹51.69 Lakh** (`5.17M`) across Jan–Aug 2026. July 2026 was the peak month (**₹64.44 Lakh** sales, **₹13.29 Lakh** profit), while April 2025 recorded the lowest sales (**₹38.90 Lakh**) and February 2024 the lowest profit (**₹7.78 Lakh**).
2. **High reliance on Electronics & Mobiles:** Electronics & Mobiles accounts for **79.32%** of total sales (**₹12.36 Cr** / `123.57M`) and **₹2.63 Cr** profit, and the Top 10 products contribute **90.85%** (**₹14.15 Cr**) of revenue. Apparel & Fashion ranks #2 in units sold (**6,452** units, **25.88%**) despite generating **6.31%** of sales (**₹98.31 Lakh**), while Pantry & Groceries contributes **0.98%** (**₹15.27 Lakh**).
3. **Returns and cancellations erase ₹1.56 Cr in sales value:** While **90.15%** of orders (**9,015**) are Delivered or Shipped, **985 orders (9.85%)** were lost to returns (**485**, `4.85%`, **₹79.61 Lakh**) or cancellations (**500**, `5.00%`, **₹76.88 Lakh**). By order count, Electronics (**300**) and Apparel (**258**) lead losses, while in rupee value **Electronics & Mobiles alone drives 79.39% (₹1.24 Cr)** of lost sales — largely from returns (**164** returned vs **136** cancelled). Apparel sees more cancellations (**148**) than returns (**110**).
4. **UPI and Amazon (FBA) lead channels:** **UPI** handles **49.72%** of orders (**4,972**) and **50.40%** of sales (**₹7.85 Cr**), ahead of Cards (**₹3.11 Cr**) and COD (**₹2.31 Cr**). **Amazon (FBA)** fulfils **70.54%** of orders (**7,054**, **₹10.75 Cr**) with the lowest return (**4.76%**) and cancellation (**4.55%**) rates. **Seller Flex** carries the highest profit margin (**21.84%**) alongside a **6.31%** cancellation rate, while **Merchant (FBM)** shows the lowest margin (**20.33%**) and highest return rate (**5.31%**).
5. **Top 3 states contribute nearly half of revenue:** **Maharashtra** (**₹2.96 Cr**, **1,840** orders), **Karnataka** (**₹2.44 Cr**, **1,515** orders), and **Delhi** (**₹2.24 Cr**, **1,444** orders) together generate **49.00%** (**₹7.63 Cr**) of total sales and **47.99%** of orders. Among smaller states, **Kerala** (**483** orders, **₹66.12 Lakh**) logs more orders than **Rajasthan** (**456** orders, **₹66.21 Lakh**) with slightly lower total sales.

## 7. Recommendations
1. **Tighten quality and pre-dispatch checks for Electronics returns:** Since Electronics & Mobiles accounts for **79.39%** (**₹1.24 Cr**) of lost sales value and **164** returns (**5.39%** return rate), improving product QC, listing clarity, and protective packaging should be the first priority. Reducing Electronics returns and cancellations by 25% would help protect roughly **₹31.06 Lakh** in sales value.
2. **Audit Seller Flex cancellations and shift high-return FBM SKUs to FBA:** **Amazon (FBA)** already posts the lowest return (**4.76%**) and cancellation (**4.55%**) rates, whereas **Merchant (FBM)** has the lowest margin (**20.33%**) and highest return rate (**5.31%**). Reviewing Seller Flex dispatch SLAs (to retain its **21.84%** margin while lowering its **6.31%** cancellation rate) and shifting high-return FBM items to FBA can likely improve net fulfilment performance.
3. **Reduce Apparel cancellations and expand smaller-state baskets:** For **Apparel & Fashion** (**148** cancellations, **5.74%** cancel rate), clearer size charts and small prepaid/UPI incentives can help curb impulse cancellations. Beyond the top 3 metros, piloting bundled offers in **Pantry & Groceries** and **Beauty & Personal Care** across growing states (such as Uttar Pradesh, Telangana, West Bengal, and Gujarat) could gradually reduce dependence on Maharashtra, Karnataka, and Delhi (**49.00%** of revenue).

## 8. How to use the dashboard
- **Navigation:** Use the horizontal **Page navigator** buttons at the top of each page (`Overview`, `Category & Product`, `Order Status`, `Payment & Geography`). In Power BI Desktop, hold **`Ctrl` + Click** to switch pages; in the exported PDF, click normally.
- **Slicers & filters:** Use the synced dropdown slicers (`Year`, `Category`, `Ship_State`) to filter all 4 pages together — KPI cards and charts update dynamically. Click any bar or donut slice to cross-filter other visuals on that page, and click empty canvas space to clear the selection.
- **Without Power BI:** Open [`screenshots/dashboard.pdf`](screenshots/dashboard.pdf) to view all 4 pages directly.

## 9. Limitations
- **Synthetic training pricing:** Some `Electronics & Mobiles` SKUs carry unrealistic retail unit prices (for example, `Laptop Backpack` averages **₹17,610** and `Power Bank 20000mAh` averages **₹17,913**). Revenue rankings reflect the provided dataset rather than real-world market prices.
- **Partial 2026 period:** 2026 covers only 8 months (**January–August 2026**), so annual totals for 2026 should not be compared directly to full-year 2024 or 2025 without using monthly averages.
- **Missing operational fields:** The dataset lacks customer IDs (for repeat-rate tracking), city/pin-code detail, actual delivery dates, return reasons, and reverse-logistics fees — `Returned` and `Cancelled` orders simply carry `₹0` profit in the source file.
-
