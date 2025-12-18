# Customer Shopping Behavior Analysis 📊

A comprehensive data analytics project showcasing end-to-end data pipeline from cleaning to business intelligence visualization.

---

## 🗺️ Project RoadMap

![Project RoadMap](RoadMap.png)

**Complete Workflow:**
1. Business Problem Identification
2. Data Modeling & EDA in Python
3. Advanced SQL Analytics
4. Interactive Power BI Dashboard
5. Project Reporting
6. GitHub Portfolio Publication
7. Stakeholder Presentation

---

## 📈 Interactive Dashboard

![Power BI Dashboard](portafolio_3_dashboard.png)

**Dashboard Overview:**
The Power BI dashboard provides a comprehensive view of customer shopping behavior with interactive filters and real-time insights.

**Key Performance Indicators (KPIs):**
- **654** Total Number of Customers
- **$58.46** Average Purchase Amount per Transaction
- **3.82** Average Review Rating (out of 5)

**Interactive Filters (Left Panel):**
- 📊 **Subscription Status:** Filter between subscribers (Yes) and non-subscribers (No)
- 👥 **Gender:** Toggle between Female and Male customer segments
- 🏷️ **Category:** Browse data by Accessories, Clothing, Footwear, and Outerwear
- 📦 **Shipping Type:** Select from 2-Day Shipping, Express, Free Shipping, Next Day Air, Standard, and Store Pickup

**Visualizations:**

1. **% of Customers by Subscription Status (Donut Chart)**
   - Non-subscribers: 73.24%
   - Subscribers: 26.76%
   - *Insight:* Significant opportunity to convert non-subscribers

2. **Revenue by Category (Bar Chart)**
   - Clothing leads with ~$18M in revenue
   - Accessories: ~$12M
   - Footwear & Outerwear: Lower contribution
   - *Insight:* Prioritize Clothing and Accessories categories

3. **Sales by Category (Bar Chart)**
   - Clothing: ~300 orders
   - Accessories: ~200 orders
   - Footwear & Outerwear: ~100-150 orders
   - *Insight:* Volume and revenue closely correlate

4. **Revenue by Age Group (Horizontal Bar Chart)**
   - Middle-aged customers: Highest revenue contributor
   - Young Adults: Second highest
   - Senior & Adult: Lower but significant contribution
   - *Insight:* Target marketing to middle-aged and young adult demographics

5. **Sales by Age Group (Horizontal Bar Chart)**
   - Mirrors revenue distribution
   - Middle-aged segment has ~150+ transactions
   - Young Adult segment: ~140+ transactions
   - *Insight:* Age-based purchasing patterns are consistent and predictable

**Dashboard Capabilities:**
- ✅ Real-time data refresh from PostgreSQL database
- ✅ Cross-filtering: Click on any chart to update all related visualizations
- ✅ Drill-down analysis: Explore metrics at category and demographic levels
- ✅ Executive summary for quick decision-making
- ✅ Actionable insights for marketing and operations teams

---

## 🎯 Project Overview

**Objective:** Analyze customer shopping behavior to identify revenue drivers, customer segments, and product performance patterns.

**Dataset:** 3,900+ customer transactions with 14 attributes including demographics, purchase behavior, and ratings.

**Technology Stack:**
- **Data Processing:** Python (Pandas, NumPy)
- **Database:** PostgreSQL
- **Analytics:** Advanced SQL (CTEs, Window Functions)
- **Visualization:** Power BI
- **Version Control:** GitHub

---

## 🔍 Key Deliverables

### 1. Data Cleaning (Python)
- ✅ Handled 154 missing values using category-wise median imputation
- ✅ Standardized column naming (snake_case)
- ✅ Created engineered features (age_group, purchase_frequency_days)
- ✅ Removed 1 redundant column
- ✅ Achieved 100% data completeness

### 2. SQL Analytics (10 Business Questions)

| # | Question | Key Insight |
|---|----------|-----------|
| 1 | Revenue by Gender | Gender-based revenue distribution |
| 2 | High-Spending Discount Users | Priority retention targets |
| 3 | Top 5 Products by Rating | Customer satisfaction drivers |
| 4 | Shipping Type Impact | Shipping method effectiveness |
| 5 | Subscription vs. Spending | Subscription program ROI |
| 6 | Discount Adoption Rate | Price sensitivity by product |
| 7 | Customer Segmentation | New / Returning / Loyal segments |
| 8 | Top 3 Products per Category | Category bestsellers |
| 9 | Repeat Buyer Subscriptions | Loyalty correlation |
| 10 | Revenue by Age Group | Demographic priorities |

### 3. Power BI Dashboard
Interactive visualizations with drill-down capabilities, real-time data refresh, and executive KPI cards.

---

## 📁 Project Files

```
Portafolio 3/
├── README.md                          # Executive summary (this file)
├── DETAILED_REPORT.md                 # Complete technical documentation
├── Data_cleaning.ipynb                # Python data cleaning notebook
├── Question_and_Querys.sql            # All 10 SQL queries
├── customer_shopping.csv              # Original dataset
├── RoadMap.png                        # Project workflow diagram
└── portafolio_3_dashboard.png         # Power BI dashboard screenshot
```

---

## 🚀 Quick Start

### Prerequisites
```bash
pip install pandas numpy sqlalchemy psycopg2-binary
```

### Steps
1. **Data Cleaning:** Run `Data_cleaning.ipynb` in Jupyter
2. **Database Setup:** Import cleaned data to PostgreSQL
3. **SQL Queries:** Execute queries from `Question_and_Querys.sql`
4. **Dashboard:** Connect Power BI to PostgreSQL database

---

## 💡 Key Findings

✅ **Subscription programs show strong ROI** with higher average spend than non-subscribers  
✅ **Top 5 products consistently rated above 4.5 stars** — focus marketing on quality  
✅ **Age group segmentation reveals distinct spending patterns** — enable targeted campaigns  
✅ **High-value discount users are key retention targets** — implement loyalty programs  
✅ **Shipping method influences purchase decisions** — optimize logistics strategy  

---

## 📊 Business Recommendations

🎯 **Retention:** Launch targeted campaigns for high-value discount users  
📦 **Inventory:** Optimize stock based on category bestsellers  
💳 **Growth:** Expand subscription marketing to new customer segments  
🌟 **Positioning:** Promote top-rated products with premium branding  
👥 **Targeting:** Develop age-specific marketing strategies  

---

## 🔗 Additional Resources

📖 **For detailed technical implementation:** See [DETAILED_REPORT.md](DETAILED_REPORT.md)  
📊 **SQL Queries:** See [Question_and_Querys.sql](Question_and_Querys.sql)  
📓 **Data Processing Steps:** See [Data_cleaning.ipynb](Data_cleaning.ipynb)  

---

## 📊 Dataset Summary

| Metric | Value |
|--------|-------|
| Total Records | 3,900+ |
| Columns (after cleaning) | 14 |
| Missing Values Resolved | 154 |
| Data Completeness | 100% |
| Storage Size | ~500 KB |

---

## 👤 About This Project

This portfolio project demonstrates:
- ✅ Complete data pipeline development
- ✅ Data cleaning and feature engineering
- ✅ Advanced SQL analytics
- ✅ Business intelligence visualization
- ✅ Professional GitHub documentation

---

**Status:** ✅ Complete | **Last Updated:** December 2024
