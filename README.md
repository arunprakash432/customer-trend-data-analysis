# Customer Shopping Behavior Analysis

End-to-end data analytics project on 3,900 retail transactions. It identifies customer trends, purchase drivers and loyalty patterns to support marketing and product decisions.

**Tech stack:** Python (Pandas, SQLAlchemy, PyMySQL) · Jupyter Lab · MySQL · Power BI

---

## Business Problem

A retail company has noticed changes in purchasing patterns across demographics, product categories and shipping options. Management wants to know which factors (discounts, reviews, seasons, payment and shipping preferences) drive purchases and repeat buying.

**Key question:** How can the company use consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?

---

## Workflow

```
Raw CSV  →  Python (cleaning + feature engineering)  →  MySQL (business queries)  →  Power BI (dashboard)
```

1. Load and clean the raw dataset in Jupyter Lab
2. Load the cleaned data into the MySQL database `customer_behavior` (table `customer`)
3. Answer 10 business questions with SQL
4. Connect Power BI to MySQL and build an interactive dashboard

---

## Dataset

**File:** `customer_shopping_behavior.csv` — 3,900 rows, 18 columns

| Group | Columns |
|-------|---------|
| Customer | Customer ID, Age, Gender, Location, Subscription Status |
| Product | Item Purchased, Category, Size, Color, Season |
| Transaction | Purchase Amount (USD), Discount Applied, Promo Code Used, Shipping Type, Payment Method |
| Behavior | Review Rating, Previous Purchases, Frequency of Purchases |

Categories: Clothing, Accessories, Footwear, Outerwear (25 unique products).

---

## 1. Data Cleaning & Feature Engineering (Python)

Notebook: `customer_behavior_analysis_python.ipynb`

| Step | Action |
|------|--------|
| Data check | Reviewed `info()`, `describe()` and null counts |
| Missing values | Filled 37 missing `Review Rating` values with the **median rating of each category** |
| Column names | Converted to snake_case; renamed `Purchase Amount (USD)` → `purchase_amount` |
| New feature: `age_group` | Split age into 4 equal quartile groups with `pd.qcut`: Young Adult, Adult, Middle-aged, Senior |
| New feature: `purchase_frequency_days` | Mapped text frequency to days (Weekly = 7, Fortnightly / Bi-Weekly = 14, Monthly = 30, Quarterly / Every 3 Months = 90, Annually = 365) |
| Redundant column | Confirmed `promo_code_used` matched `discount_applied` in every row and dropped it |
| Load to database | Wrote the cleaned DataFrame to MySQL with SQLAlchemy + PyMySQL |

---

## 2. SQL Analysis (MySQL)

Queries and results are in `screenshots/SQL-01.png` to `SQL-10.png`.

| # | Business Question | SQL Concepts | Result |
|---|-------------------|--------------|--------|
| Q1 | Total revenue by gender | `GROUP BY`, `SUM` | Male $157,890 · Female $75,191 |
| Q2 | Customers who used a discount but spent above average | Subquery | List of high-value discount users |
| Q3 | Top 5 products by average review rating | `AVG`, `CAST`, `ORDER BY`, `LIMIT` | Gloves 3.86, Sandals 3.84, Boots 3.82, Hat 3.80, Skirt 3.78 |
| Q4 | Average purchase: Standard vs Express shipping | `WHERE IN`, `AVG` | Express $60.48 · Standard $58.46 |
| Q5 | Subscribers vs non-subscribers: spend and revenue | `COUNT`, `AVG`, `SUM` | Subscribers: 1,053 customers, $59.49 avg · Non-subscribers: 2,847 customers, $59.87 avg |
| Q6 | Top 5 products by discount usage rate | `CASE WHEN` | Hat 50.00%, Sneakers 49.66%, Coat 49.07%, Sweater 48.17%, Pants 47.37% |
| Q7 | Segment customers into New, Returning, Loyal | CTE, `CASE` | Loyal 3,116 · Returning 701 · New 83 |
| Q8 | Top 3 most purchased products in each category | CTE, `ROW_NUMBER() OVER (PARTITION BY)` | Jewelry, Blouse, Pants, Sandals, Jacket lead their categories |
| Q9 | Are repeat buyers (>5 previous purchases) more likely to subscribe? | `WHERE`, `GROUP BY` | 958 subscribed · 2,518 not subscribed |
| Q10 | Revenue by age group | `GROUP BY`, `ORDER BY` | Young Adult $62,143 · Middle-aged $59,197 · Adult $55,978 · Senior $55,763 |

Segment rules used in Q7: New = 1 previous purchase, Returning = 2–10, Loyal = more than 10.

---

## 3. Power BI Dashboard

File: `customer_behavior_dashboard.pbix`

![Customer Behavior Dashboard](screenshots/PowerBI-Dashboard.png)

**KPI cards:** 3.9K customers · $59.76 average purchase amount · 3.75 average review rating

**Visuals:**
- % of customers by subscription status (donut)
- Revenue and sales by category
- Revenue and sales by age group

**Slicers:** Subscription Status, Gender, Category, Shipping Type

---

## Key Insights

- **Revenue:** $233,081 in total. Clothing contributes 44.7% ($104,264), followed by Accessories at 31.8%.
- **Gender:** Male customers generate 67.7% of revenue.
- **Subscriptions:** Only 27% of customers subscribe, and subscribers spend slightly less per purchase than non-subscribers ($59.49 vs $59.87). The subscription currently does not increase spend.
- **Loyalty:** 80% of customers are Loyal (more than 10 previous purchases), but only 27.6% of repeat buyers subscribe.
- **Discounts:** 43% of purchases used a discount. Hats, Sneakers and Coats are discounted in about half of all purchases.
- **Shipping:** Express customers spend about $2 more per purchase than Standard customers.
- **Age:** Young Adults contribute the most revenue, but all four age groups fall within a narrow range ($55.8K–$62.1K).

## Recommendations

1. **Redesign the subscription offer:** Target loyal repeat buyers who have not subscribed with benefits tied to purchase frequency.
2. **Review discounts on high-discount items:** Test lower discount rates on Hats, Sneakers and Coats to protect margins.
3. **Promote top-rated products:** Use Gloves, Sandals and Boots in campaigns to build trust.
4. **Grow female customer revenue:** Female customers generate less than half of male revenue; run targeted campaigns to close the gap.
5. **Upsell Express shipping:** Offer Express upgrades at checkout, since these customers spend more per order.

---

## Repository Structure

```
customer-trend-data-analysis/
├── customer_shopping_behavior.csv            # Raw dataset
├── customer_behavior_analysis_python.ipynb   # Cleaning, feature engineering, MySQL load
├── customer_behavior_dashboard.pbix          # Power BI dashboard
├── screenshots/
│   ├── 01-jupyter-lab.png … 10-jupyter-lab.png   # Python steps
│   ├── SQL-01.png … SQL-10.png                   # SQL queries and results
│   └── PowerBI-Dashboard.png
└── README.md
```

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/arunprakash432/customer-trend-data-analysis.git
   cd customer-trend-data-analysis
   ```
2. Create the database in MySQL:
   ```sql
   CREATE DATABASE customer_behavior;
   ```
3. Install the Python libraries:
   ```bash
   pip install pandas sqlalchemy pymysql jupyterlab
   ```
4. Open `customer_behavior_analysis_python.ipynb` in Jupyter Lab, update the MySQL username and password, and run all cells. This creates the `customer` table.
5. Run the SQL queries (see `screenshots/SQL-*.png`) in MySQL Workbench.
6. Open `customer_behavior_dashboard.pbix` in Power BI Desktop and refresh the MySQL connection.

---

## Author

**Arunprakash K**
GitHub: [arunprakash432](https://github.com/arunprakash432)
