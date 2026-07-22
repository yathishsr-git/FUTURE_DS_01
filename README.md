# FUTURE_DS_01
Business Sales Performance Analytics — Riverside Roasters
📌 Overview
This project analyzes a full year (FY2025) of sales data for Riverside Roasters, a simulated small business with two physical coffee shops (Downtown & Uptown) and an online store. The goal was to go beyond just building charts — to answer the questions a real business owner would ask:
Which products generate the most revenue?
How do sales change over time?
Which categories or regions are most profitable?
Where should the business focus to grow faster?
📊 Dataset
Type: Simulated / self-created, built to reflect realistic small-business sales patterns
Size: 3,265 transactions across FY2025 (Jan–Dec)
Fields: Order ID, Date, Category, Product, Region, Customer Type, Quantity, Unit Price, Revenue, Cost, Profit
Structure: 4 product categories (Coffee Beans, Brewing Equipment, Merchandise, Subscriptions), 3 sales channels (Downtown Store, Uptown Store, Online Shop), New vs. Returning customers
Realistic seasonality (holiday peak in Nov–Dec, summer dip in Jun–Aug) and steady month-over-month growth were built into the data to mimic real business behavior.
📁 File: riverside_roasters_sales_2025.csv
🛠️ Tools Used
Python (pandas, NumPy) — data generation and analysis
Microsoft Excel (openpyxl) — dashboard build, KPI formulas, charts
LibreOffice — dashboard export to image/PDF for sharing
📈 What's in the Dashboard
Riverside_Roasters_Sales_Dashboard.xlsx contains three tabs:
Raw Data — full transaction log as a formatted Excel Table
Dashboard — KPI cards (Total Revenue, Profit, Margin, Orders, AOV) and 4 live charts (all built on SUMIFS/COUNTIFS formulas, not hardcoded values):
Monthly Revenue & Profit Trend
Top 10 Products by Revenue
Revenue Share by Category
Revenue by Region/Channel
Insights & Recommendations — written business analysis and action items
🔍 Key Insights
$180K revenue at a 51% profit margin across 3,265 orders; strong holiday-season surge (~55% above the year's average month) in Nov–Dec, with a June dip.
Brewing Equipment drives 62% of revenue — larger than the core coffee beans category.
Subscriptions are a small but high-margin, recurring revenue stream worth expanding.
Returning customers generate 58% of revenue, showing retention is already this business's biggest growth engine.
All three sales channels run similar margins — the Online Shop's lower revenue is a traffic issue, not a pricing or cost problem.
✅ Recommendations
Promote the beans subscription at checkout to grow recurring revenue.
Run a mid-summer promotion to offset the June–August slowdown.
Bundle top equipment sellers with beans/subscriptions to cross-sell into the core product line.
Invest in online acquisition — the online channel has the most room to grow at no margin penalty.
Introduce a loyalty program to reward and expand the already-strong returning-customer base.
📂 Repository Contents
├── riverside_roasters_sales_2025.csv          # Raw dataset
├── Riverside_Roasters_Sales_Dashboard.xlsx     # Full dashboard workbook
├── dashboard_screenshot.png                    # Dashboard preview image
└── README.md
🎓 About This Project
Completed as part of a Data Science & Analytics internship task, applying real-world analyst skills — data cleaning, KPI analysis, trend analysis, and business storytelling — to a self-created small-business dataset.
