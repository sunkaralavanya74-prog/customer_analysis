# customer_analysis
Data Analytics project showcasing customer behavior analysis using python , SQL and Power Bi
# Customer Shopping Behaviour Analysis

## 📌 Project Overview

This project analyses customer shopping data to understand spending patterns, product performance, discounts and subscriptions.

It follows an end-to-end workflow: data cleaning, Exploratory Data Analysis (EDA), SQL analysis in PostgreSQL and a Power BI dashboard.

## 🎯 Business Objectives

- Compare revenue across gender, age and product categories.
- Find top-rated and frequently discounted products.
- Compare subscribers with non-subscribers.
- Segment customers by previous purchases.
- Present findings through an interactive dashboard.

## 📂 Dataset

**Dataset Name:** Customer Shopping Behaviour

**Source:** Kaggle

**Dataset Size:** 3,900 rows and 19 columns.

The dataset contains:

- Customer demographics
- Items and categories
- Purchase amounts and review ratings
- Subscription and discount status
- Shipping type and purchase frequency

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data loading and EDA |
| Pandas | Data cleaning and manipulation |
| SQLAlchemy & psycopg2 | Connecting Python to PostgreSQL |
| PostgreSQL | SQL analysis |
| Power BI | Interactive dashboard |

## 🔄 Project Workflow

### 1. Data Loading
- Loaded the CSV file using Pandas.

### 2. Exploratory Data Analysis (EDA)
- Checked data types, summary statistics and missing values.

### 3. Data Cleaning
- Standardised column names.
- Removed the duplicate `promo_code_used` column.
- Created `age_group` and `purchase_frequency_days`.

### 4. SQL Analysis
- Loaded the data into PostgreSQL.
- Answered 10 business questions using aggregations, subqueries, CTEs, `CASE` and window functions.

### 5. Power BI Dashboard
- Created KPI cards, charts and filters.

## 📊 Dashboard Highlights

| KPI | Value |
|---|---:|
| Total Customers | 3,900 |
| Total Revenue | $233,081 |
| Average Purchase Amount | $59.76 |
| Average Review Rating | 3.75 |

### Key Analysis Areas

- Revenue and sales by category
- Gender and subscription breakdowns
- Discounts by season

## 📈 Key Results

- Male customers generated about 68% of revenue.
- Clothing led with about 45% of revenue.
- Only 27% of customers subscribe, and they do not spend more on average.
- About 80% of customers have more than 10 previous purchases.

## 💼 Recommendations

- Test new subscriber benefits and track whether spending rises.
- Trial a loyalty programme for repeat customers.
- Review whether frequent discounts are needed.
- Keep Clothing well stocked.

## ⚙️ How to Run the Project

**Step 1: Clone the Repository**

```bash
git clone https://github.com/sunkaralavanya74-prog/customer-behaviour-analysis.git
```

**Step 2: Install Python Libraries**

```bash
pip install pandas sqlalchemy psycopg2-binary jupyter
```

**Step 3: Run the Notebook**

Create a PostgreSQL database named `customer_behaviour`, add your own credentials in the notebook and run it.

**Step 4: Run SQL Queries**

Open `customer_behaviour.sql` in pgAdmin and execute the queries.

**Step 5: Open the Dashboard**

Open `customer_behavior.pbix` in Power BI Desktop and update the data source if needed.

## 📁 Repository Structure

```text
customer-behaviour-analysis/
├── customer_shopping_behaviour.csv
├── customer_behaviour.ipynb
├── customer_behaviour.sql
├── customer_behavior.pbix
└── README.md
```

## 💡 Skills Demonstrated

- Data Cleaning and Preparation
- Exploratory Data Analysis
- Python and SQL
- Power BI Dashboard Development
- Analytical Thinking

## 👩‍💻 Author

**Lavanya Sunkara**

B.Tech – Artificial Intelligence & Data Science

Aspiring Data Analyst

**GitHub:** [sunkaralavanya74-prog](https://github.com/sunkaralavanya74-prog)

---

*This project was developed as part of my Data Analytics portfolio.*
