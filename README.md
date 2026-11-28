# Customer_behavior_Analysis
An end-to-end Data Analytics project analyzing 3,900 customer shopping transactions using Python, PostgreSQL, SQL, and Power BI to uncover customer behavior, purchasing patterns, revenue trends, and actionable business insights.
# 🛍️ Customer Shopping Behavior Analysis

## 📌 Project Overview

This project focuses on analyzing customer shopping behavior using transactional data from **3,900 purchases** across different product categories.

The main objective is to identify customer purchasing patterns, spending behavior, product preferences, customer segments, and subscription trends to generate meaningful business insights and support data-driven decision-making.

The project follows an end-to-end data analytics workflow using Python, PostgreSQL, SQL, and Power BI.

## 🎯 Project Objectives

- Analyze customer purchasing and spending patterns.
- Understand revenue distribution across different customer segments.
- Identify top-rated and most-purchased products.
- Compare shopping behavior between subscribers and non-subscribers.
- Analyze discount usage and customer loyalty.
- Build an interactive Power BI dashboard.
- Generate actionable business recommendations.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and exploratory data analysis |
| Pandas | Data manipulation and preprocessing |
| PostgreSQL | Database storage and management |
| SQL | Business analysis and querying |
| Power BI | Interactive dashboard and visualization |
| Jupyter Notebook | Python analysis |

## 📂 Dataset Information

The dataset contains customer shopping transaction information.

- **Total Records:** 3,900
- **Total Columns:** 18
- **Missing Values:** 37 in the Review Rating column

### Key Features

- Customer Demographics: Age, Gender, Location, Subscription Status
- Purchase Details: Item Purchased, Category, Purchase Amount, Season, Size, Color
- Shopping Behavior: Discount Applied, Previous Purchases, Purchase Frequency
- Customer Feedback: Review Rating
- Delivery Information: Shipping Type

## 🔍 Project Workflow

### 1. Data Cleaning & Exploratory Data Analysis (Python)

Performed data preparation and cleaning using Python and Pandas.

Activities included:

- Loaded and explored the dataset using Pandas.
- Used `df.info()` and `df.describe()` for initial exploration.
- Checked and handled missing values in the Review Rating column using category-wise median imputation.
- Standardized column names using snake_case.
- Created an `age_group` column through feature engineering.
- Created a `purchase_frequency_days` column.
- Removed the redundant `promo_code_used` column after checking its relationship with `discount_applied`.
- Connected Python with PostgreSQL and loaded the cleaned dataset.

### 2. SQL Analysis (PostgreSQL)

Used SQL queries to answer important business questions.

The analysis included:

1. Revenue by Gender
2. High-Spending Discount Users
3. Top 5 Products by Average Rating
4. Shipping Type Comparison
5. Subscribers vs. Non-Subscribers
6. Discount-Dependent Products
7. Customer Segmentation (New, Returning, Loyal)
8. Top 3 Products per Category
9. Repeat Buyers & Subscription Analysis
10. Revenue by Age Group

### 3. Power BI Dashboard

Developed an interactive dashboard to visualize customer shopping behavior.

The dashboard includes:

- Total Number of Customers
- Average Purchase Amount
- Average Review Rating
- Customer Distribution by Subscription Status
- Revenue by Product Category
- Sales by Category
- Revenue by Age Group
- Sales by Age Group

Interactive filters allow users to explore the data by:

- Subscription Status
- Gender
- Category
- Shipping Type

## 📊 Key Business Insights

Some important findings from the SQL analysis include:

- **Revenue by Gender:** Male customers generated 157,890 in revenue, while female customers generated 75,191.
- **Shipping Type:** Express shipping customers had an average purchase amount of 60.48 compared to 58.46 for Standard shipping.
- **Customer Segmentation:** 3,116 customers were classified as Loyal, 701 as Returning, and 83 as New.
- **Subscription Status:** 1,053 customers were subscribers, while 2,847 were non-subscribers.
- **Top-Rated Products:** Gloves, Sandals, Boots, Hat, and Skirt were among the five highest-rated products.
- **Discount-Dependent Products:** Hat had the highest discount rate at 50%.

## 💡 Business Recommendations

Based on the analysis, the following recommendations were identified:

1. **Boost Subscriptions:** Promote exclusive benefits and offers to encourage more customers to subscribe.
2. **Customer Loyalty Programs:** Reward repeat buyers to strengthen customer retention.
3. **Review Discount Policy:** Balance discount-driven sales with profitability.
4. **Product Positioning:** Highlight top-rated and best-selling products in marketing campaigns.
5. **Targeted Marketing:** Focus on high-revenue age groups and customers using express shipping.

## 📈 Project Outcome

This project helped transform raw shopping transaction data into meaningful business insights through data cleaning, exploratory analysis, SQL querying, and interactive visualization.

It demonstrates the practical application of data analytics tools in understanding customer behavior and supporting business decisions.

## 👨‍💻 Author

**Praneel Shigwan**

Aspiring Data Analyst | Learning Data Analytics & Data Science

- GitHub: [PraneelShigwan](https://github.com/PraneelShigwan)

---

⭐ If you find this project interesting, feel free to explore the repository!
