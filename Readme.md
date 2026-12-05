# 📊 Amazon Sales & Order Fulfillment Analysis

## 📌 Project Overview
An end-to-end data analytics project examining Amazon India e-commerce order data (`Amazon_Sales.csv`). Using **Python** for data cleaning and exploratory data analysis (EDA) and **Tableau** for interactive business intelligence, this project uncovers revenue trends, product category demand, B2B vs. B2C customer distribution, fulfillment performance, and state-level sales concentration.

---

## 🛠️ Tech Stack & Tools
* **Data Cleaning & EDA:** Python (Pandas, NumPy, Matplotlib, Seaborn)
* **BI & Data Visualization:** Tableau Public / Tableau Desktop (`.twbx`)
* **Reporting & Documentation:** Jupyter Notebook (`.ipynb`), Microsoft Word, PDF
* **Version Control:** Git & GitHub

---

## 📂 Repository Structure
```text
Amazon-Sales-Analysis/
├── data/
│   ├── Amazon_Sales.csv                 # Raw transactional dataset
│   └── amazon_sales_cleaned.csv         # Cleaned & preprocessed dataset
├── notebook/
│   ├── data_cleaning.ipynb              # Data cleaning, null handling & formatting
│   └── sales_analysis.ipynb             # Exploratory Data Analysis & visual charts
├── Image/charts/
│   ├── amazon_sales_dashboard.png       # Main Tableau executive dashboard
│   ├── monthly_revenue_trend.png        # Monthly revenue trend chart
│   ├── Revenue_by_Product_Category.png  # Category revenue breakdown
│   └── top_10_states_by_revenue.png     # Top 10 states performance
├── visuals/
│   └── Amazon_Sales_Dashboard.twbx      # Interactive Tableau packaged workbook
├── reports/
│   ├── Amazon_Sales_Report.pdf          # Final analytical summary report (PDF)
│   └── Amazon_Sales_Report.docx         # Editable project report
└── README.md
```

---

## 📈 Interactive Tableau Dashboard
![Amazon Sales Dashboard](Image/charts/amazon_sales_dashboard.png)

---

## 📊 Key Analytical Visuals

### 1. Monthly Revenue Trend & Top 10 States

| Monthly Revenue Trend | Top 10 States by Revenue |
| :---: | :---: |
| ![Monthly Revenue](Image/charts/monthly_revenue_trend.png) | ![Top 10 States](Image/charts/top_10_states_by_revenue.png) |

### 2. Product Category & Customer Segment (B2B vs. B2C)

| Revenue by Product Category | B2B vs. B2C Distribution |
| :---: | :---: |
| ![Category Revenue](Image/charts/Revenue_by_Product_Category.png) | ![B2B vs B2C](Image/charts/b2b_vs_b2c_donut_chart.png) |

### 3. Fulfillment & Order Status Breakdown

| Fulfillment Distribution | Order Status Distribution |
| :---: | :---: |
| ![Fulfillment](Image/charts/fulfillment_distribution.png) | ![Order Status](Image/charts/order_status_distribution.png) |

---

## 💡 Key Highlights & Workflow
1. **Data Cleaning (`data_cleaning.ipynb`):** Standardized raw order dates, handled missing values, removed duplicate records, and exported `amazon_sales_cleaned.csv` for downstream BI reporting.
2. **Exploratory Data Analysis (`sales_analysis.ipynb`):** Analyzed revenue by product category, most popular apparel sizes, order quantity distribution, B2B vs. B2C split, fulfillment channels, and cancellation rates.
3. **Executive Reporting (`Amazon_Sales_Dashboard.twbx` & `Amazon_Sales_Report.pdf`):** Built an interactive Tableau dashboard and documented actionable insights for inventory and regional sales optimization.

---

## 🚀 How to Run This Project
1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Open `notebook/data_cleaning.ipynb` and `notebook/sales_analysis.ipynb` in Jupyter Notebook or VS Code to review the Python workflow.
3. Open `visuals/Amazon_Sales_Dashboard.twbx` in Tableau Desktop or Tableau Public to interact with the filters and KPIs.

---

## 📬 Connect With Me
* **LinkedIn:** [Shruti Jaiswal](https://linkedin.com)
* **GitHub:** [@shrutijaiswal0751](https://github.com)
