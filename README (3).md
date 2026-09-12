# 📊 Customer Churn Analysis & Customer Intelligence

## 📌 Overview

This project analyzes customer churn for an OTT subscription platform
using SQL and Python. It integrates customer demographics, subscription
information, and customer-support interactions to answer three
questions: **Who is churning, why are they leaving, and when is churn
highest?**

## 🛠️ Tech Stack

-   SQL / SQLite
-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Jupyter Notebook

## 🗄️ Database

The project uses `customer_churn_1.db` with three relational tables:

### 👤 `db_customer`

Customer demographics including `customerid`, `name`, `country`,
`State`, `gender`, `dob`, `interests`, and `pincode`.

### 📅 `db_subscription`

Subscription and revenue information including `customerid`,
subscription dates, `subscription_type`, `plan_type`, `contract_type`,
`cancellation_date`, `cancellation_reason`, `monthly_charges`, `cltv`,
and `churn_score`.

### 🎧 `db_support`

Customer-support information including `customerid`, `complaint_date`,
`Escalations`, `csat_score`, `col_1`, and `comment`.

The tables are linked through `customerid`.

## 🔄 Project Workflow

1.  **Data extraction** -- connect SQLite with Python using `sqlite3`
    and load tables with Pandas.
2.  **Data cleaning** -- validate data types, select/rename columns,
    perform quality checks, and handle missing values.
3.  **Feature engineering** -- calculate tenure, churn indicators,
    customer aging, risk segments, and revenue-at-risk measures.
4.  **EDA** -- use aggregations, `groupby`, pivot tables, and
    segment-level analysis.
5.  **Visualization** -- create charts using Matplotlib and Seaborn.
6.  **Business reporting** -- translate analytical findings into
    retention actions.

## 📈 Key KPIs

-   Churn Rate = Churned Customers / Total Customers
-   Retention Rate = 1 − Churn Rate
-   Churn by Plan Type
-   Churn by State
-   ARPU
-   Average Customer Tenure
-   Revenue at Risk
-   Escalation Rate
-   Average Complaints per Customer
-   Escalation-to-Churn comparison

## 🔍 Key Findings

The original analysis reports: - 📉 **Churn Rate: 28.6%** - **Retention
Rate: 71.4%** - 📦 **Basic plan:** largest share of churned customers -
**Karnataka:** most affected state - 📅 **September 2024:** highest churn
period - **Average tenure:** 1,451 days - **ARPU:** ₹18.8 - **Total
revenue:** 395 - **Revenue loss due to churn:** 74 - **CLTV lost:**
2,047 - **Revenue loss:** 18% - 🔄 **Monthly vs annual churn:** 55.6% vs
8.3%

## 💡 Business Insights

### 🔁 Contract Migration

Monthly-contract customers show substantially higher churn than
annual-contract customers. A targeted migration strategy can encourage
suitable high-risk monthly customers to move toward longer-term
contracts.

### 📍 Karnataka Investigation

Karnataka should be treated as a priority geography. Recommended
investigation areas include pricing changes, customer complaints,
technical issues, service experience, content dissatisfaction, and
competitive offers.

### 📦 Basic Plan Retention

The Basic plan contributes the largest number of churned customers.
Pricing, features, and customer experience should be examined for this
segment.

### 🎧 Support Intelligence

Complaint, escalation, and CSAT information can be joined with
subscription data to identify relationships between support experience
and churn.

### 🎯 Risk-Based Retention

Prioritize High- and Medium-risk customers using churn score, CLTV,
plan, contract type, complaints, and support escalations.

## 🚀 Recommended Actions

1.  Investigate elevated churn in Karnataka.
2.  Review pricing or product changes around September 2024.
3.  Analyze complaints and technical issues in high-churn segments.
4.  Prioritize high-value High/Medium churn-risk customers.
5.  Encourage suitable monthly customers to migrate to annual contracts.
6.  Analyze competitor switching and cancellation reasons.
7.  Use CLTV to prioritize retention campaigns.
8.  Reach high-risk customers through email, SMS, calls, and targeted
    offers.

## 💼 Portfolio Value

This project demonstrates an end-to-end analytics pipeline:

`SQLite → SQL → Python/Pandas → Data Cleaning → Feature Engineering → EDA → KPI Analysis → Visualization → Business Insights → Retention Strategy`

It demonstrates practical skills in SQL querying, relational data
analysis, Python analytics, customer segmentation, churn analysis,
revenue impact analysis, CLTV analysis, support analytics,
visualization, and business storytelling.

## ▶️ How to Run

Install the required Python packages:

``` bash
pip install pandas numpy matplotlib seaborn jupyter
```

Start Jupyter:

``` bash
jupyter notebook
```

Open the notebook and connect to the database:

``` python
import sqlite3
import pandas as pd

conn = sqlite3.connect("customer_churn_1.db")
```

Make sure `customer_churn_1.db` is in the same folder as the notebook.

## 🏁 Conclusion

The analysis shows that churn is concentrated in specific customer
segments rather than being evenly distributed. Contract structure, plan
type, geography, timing, support interactions, and customer value
provide useful signals for retention decisions. The key opportunities
are reducing monthly-contract churn, investigating Karnataka and
September 2024, and prioritizing retention by customer value.
