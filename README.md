# 📊 Hypermarket Customer Loyalty & Churn Analytics — Power BI

Interactive Power BI dashboard analysing customer loyalty, retention, churn and point redemptions for a hypermarket, built with Power Query and DAX.

![Dashboard](hypermarket_analysis.png)

## 📌 Business Problem
The loyalty and retention team needed to understand loyalty-point behaviour, active vs churned customers, and how segments differ in engagement, to support churn-prevention marketing.

## 📈 Dashboard Overview
| Visual | Purpose |
|---|---|
| KPI cards | Total Customers, Churn Rate, Avg Points Earned, Avg Points Redeemed, Total Points Redeemed |
| Donut chart | Customer split by segment (Loyal / Active / Inactive / Churned) |
| Bar chart | Avg points earned by gender |
| Line chart | Monthly active customers trend with average reference line |
| Table | Segment summary: customers, avg value, avg points earned/redeemed |
| Slicers | Date, Gender, Segment |

## 🧮 Customer Segmentation Logic
| Segment | Rule |
|---|---|
| Loyal | Last transaction Jan–Mar 2013 and total value > 10,000 |
| Active | Last transaction Jan–Mar 2013 (not Loyal) |
| Inactive | Last transaction Sep–Dec 2012 |
| Churned | Everyone else |

## 🧠 DAX Measures
`Avg_Points_Earned` · `Avg_Points_Redeemed` · `Churn_Rate_Pct` · `Active_Customers`

## 💡 Key Insights
- **50.96%** of customers (1,274 of 2,500) have not purchased since Dec 2012.
- Only **23 Loyal customers (0.92%)** but their avg value is **29,709**, about **64×** a Churned customer (467).
- **Female** customers earn the most points on average (663 vs 453 for Male).
- Active customers peaked in **Jan 2013 (705)**, then fell by **181** in Feb 2013.
- Avg points redeemed (61) is far below avg earned (470), so most members are passive accumulators.

## 🛠️ Tools
Power BI Desktop · Power Query · DAX · Data modelling · SQL (see companion repo)

## 🔗 Related
SQL analysis of the same case study: [customer-loyalty-retention-sql](https://github.com/gd707/customer-loyalty-retention-sql)

## 📁 Files
- `hypermarket.pbix` — Power BI report
- `hypermarket_analysis.png` — dashboard screenshot

> Dataset is from a Data Visualization & Analytics assessment (scored 90/100).

## 👤 Author
**Devender** — Aspiring Data Analyst | SQL · Python · Power BI
