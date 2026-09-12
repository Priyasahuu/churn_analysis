# 📊 Customer Churn Analysis & Customer Intelligence

> An end-to-end data analytics project focused on understanding customer churn, identifying high-risk customer segments, and translating data into actionable retention strategies.

---

## 📌 Project Overview

Customer churn is one of the major challenges for subscription-based businesses, especially in the highly competitive OTT industry.

This project analyzes customer behavior to understand:

- 👤 **Who** is churning?
- 🔍 **Why** are customers leaving?
- 📅 **When** is churn highest?
- 💰 What is the potential **revenue impact** of churn?
- 🎯 Which customers should be prioritized for retention?

The analysis integrates customer demographics, subscription information, and customer-support interactions using a relational SQLite database.

---

## 🎯 Business Objective

The primary objective of this project is to identify the major drivers of customer churn and determine high-risk customer segments.

The analysis focuses on:

- Customer churn and retention
- Subscription plan performance
- Monthly vs annual contract behavior
- State-wise churn
- Customer tenure
- Revenue at risk
- Customer Lifetime Value (CLTV)
- Customer complaints and support escalations
- Churn-risk segmentation

The ultimate goal is to convert analytical findings into **data-driven customer retention strategies**.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| 🐍 Python | Data analysis and processing |
| 🗄️ SQLite | Relational database |
| 🐼 Pandas | Data manipulation and analysis |
| 🔢 NumPy | Numerical calculations |
| 📊 Matplotlib | Data visualization |
| 📈 Seaborn | Statistical visualization |
| 📓 Jupyter Notebook | Analysis environment |
| 🔎 SQL | Data extraction and querying |

---

## 🗄️ Database Structure

The project uses the SQLite database:

`customer_churn_1.db`

The database contains three relational tables connected using `customerid`.

### 👤 `db_customer`

Contains customer demographic information:

- `customerid`
- `name`
- `country`
- `State`
- `gender`
- `dob`
- `interests`
- `pincode`

### 📅 `db_subscription`

Contains subscription and revenue information:

- `customerid`
- `subscription_start_date`
- `subscription_type`
- `renewal_date`
- `plan_type`
- `contract_type`
- `cancellation_date`
- `cancellation_reason`
- `monthly_charges`
- `cltv`
- `churn_score`

### 🎧 `db_support`

Contains customer-support information:

- `customerid`
- `complaint_date`
- `Escalations`
- `csat_score`
- `col_1`
- `comment`

### 🔗 Relationship

```text
db_customer
     │
     │ customerid
     ▼
db_subscription
     │
     │ customerid
     ▼
db_support
