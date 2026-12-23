# E-Commerce & Marketing Data Analytics Project

**Author:** Akash Acharya  
**Tools Used:** Microsoft Power BI, Advanced Excel, Python (Pandas, NumPy)

## Project Overview
An end-to-end e-commerce and marketing analytics project analyzing **1,733 valid (delivered) orders**, customer behavior, product profitability, refund risks, and marketing channel efficiency.

## Repository Contents
- `Data_Analytics_Practical_Test_2.pbix` – Interactive Power BI dashboard with a star-schema data model and DAX measures.
- `Akash_Acharya_Advanced_Excel_Assessment.xlsx` – Complete Excel workbook featuring dynamic lookups, `Channel_Month_Analysis`, `Customer_Lifetime_Analysis`, PivotTable Dashboard with slicers, and an `Exception_Report`.
- `Akash_Acharya_Python_Assessment.ipynb` – Google Colab notebook covering data cleaning, merging, channel performance aggregation, and customer/product analysis.
- `Channel_Performance.csv` – Exported channel-level performance summary sorted by Net Revenue (descending).

## Key Business Findings
- **Top Revenue Channel:** **Organic Search** leads with **418 valid orders**, **5,249,488** Net Revenue, and **1,646,180** Gross Profit (7.66% refund rate).
- **Marketing Efficiency (ROAS):** **Direct** delivers the highest ROAS (**3.27** on 1,284,200 spend), while **Paid Search** carries the highest spend (15,908,900) with the lowest ROAS (**0.31**) and highest refund rate (**11.20%**).
- **Best Conversion Rate:** **Email** achieves the highest order conversion rate (**0.11%**).
- **Top 5 Products by Gross Profit:**
  1. Gaming Mouse (`EP008`) – 551,889.60
  2. Action Camera (`EP007`) – 466,982.15
  3. Electric Kettle (`EP017`) – 459,943.71
  4. Mechanical Keyboard (`EP009`) – 441,745.58
  5. Tablet Mini (`EP004`) – 429,830.35
- **Refund-Risk Customers (≥ 4 valid orders):** Top flagged accounts include `EC0251` (83.33% refund rate – 5/6 orders), `EC0363` (75.00% – 3/4 orders), and `EC0170` (60.00% – 3/5 orders).

## How to Explore
1. Open the `.pbix` file in **Power BI Desktop** for interactive visuals.
2. Open the `.xlsx` file in **Microsoft Excel** to inspect formulas, PivotTables, and slicers.
3. Run the `.ipynb` notebook in **Google Colab** or Jupyter Notebook to reproduce the Python pipeline.
