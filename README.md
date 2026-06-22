# 📊 Customer Shopping Behavior Analysis

An end-to-end data analytics project analyzing retail customer shopping trends to uncover actionable business insights using **SQL**, **Python**, and **Power BI**.

---

## 📌 Project Overview

This project simulates a real-world corporate data analytics workflow — taking raw retail transaction data through the full pipeline: cleaning, exploration, SQL-based business analysis, interactive visualization, and stakeholder reporting.

The goal is to answer key business questions around customer segments, purchase behavior, loyalty patterns, and revenue drivers.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python (Pandas, Matplotlib, Seaborn) | Data cleaning, EDA, loading to DB |
| PostgreSQL + SQL | Business question analysis |
| Power BI | Interactive dashboard |
| Gamma AI | Presentation deck |

---

## 📁 Project Structure

```
├── Customer_Shopping_Behavior_Analysis.ipynb  # Python EDA + DB loading
├── customer_behavior_sql_queries.sql          # 15 business SQL queries
├── customer_behavior_dashboard.pbix           # Power BI dashboard
├── customer_shopping_behavior.csv             # Raw dataset
├── Customer Shopping Behavior Analysis.pdf    # Project report
├── Customer-Shopping-Behavior-Analysis.pptx  # Presentation deck
└── Business Problem Document.pdf             # Problem statement
```

---

## 🔍 Key Business Questions Answered

- Which customer segments generate the most revenue?
- Do subscribed customers spend more than non-subscribers?
- What are the top products by category and review rating?
- How does shipping type affect average purchase amount?
- Which age groups contribute most to total revenue?
- What payment method does each age group prefer?
- How can we identify churn-risk customers early?
- Which season and category combination drives highest revenue?

---

## 💡 Key Findings

- Subscribed customers generate significantly higher revenue per transaction compared to non-subscribers
- Loyal customers (10+ purchases) show a much stronger subscription conversion rate
- Customers who used discounts still matched or exceeded the average spend — discount strategy is effective
- Top 3 age groups drive over 60% of total revenue
- Clothing & Accessories dominate revenue across all seasons

---

## 📊 Project Workflow

```
Raw CSV Data
    ↓
Python — Data Cleaning & EDA
    ↓
PostgreSQL — Business Analysis (15 SQL Queries)
    ↓
Power BI — Interactive Dashboard
    ↓
Report + Presentation
```

---

## 🚀 How to Run

1. Clone the repository
```bash
git clone https://github.com/shriram-narasimhan/customer-behavior-analysis.git
cd customer-behavior-analysis
```

2. Open `Customer_Shopping_Behavior_Analysis.ipynb` and run all cells to clean data and load into your SQL database

3. Open `customer_behavior_sql_queries.sql` in your SQL client and run queries against the loaded table

4. Open `customer_behavior_dashboard.pbix` in Power BI Desktop and connect to your database

---

## 🙏 Credits

Dataset and project inspiration: [Amlan Mohanty](https://github.com/amlanmohanty1)

---

## 👤 Author

**Shriram Narasimhan**  
B.Tech Artificial Intelligence & Data Science, SVCE Chennai  
[LinkedIn](https://linkedin.com/in/shriram-narasimhan-83bb5529b) | [GitHub](https://github.com/shriram-narasimhan)