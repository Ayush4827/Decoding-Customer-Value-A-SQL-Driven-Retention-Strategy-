# Decoding Customer Value: A SQL-Driven Retention Strategy

> An end-to-end customer analytics project that leverages Python, SQL, and Power BI to identify high-value customers, measure promotional dependency, and design a data-driven retention strategy for a D2C fashion brand.

---

## Business Problem

A Direct-to-Consumer (D2C) fashion brand wanted to understand:

- Which customers generate the most value
- How loyal their customer base is
- Whether discounts are driving purchases or merely reducing margins
- Which regions present growth opportunities
- What characteristics define an ideal customer

The goal was to transform raw customer data into actionable business intelligence and strategic recommendations that support retention and profitability.

---

## Project Objectives

- Analyze customer demographics and purchasing behavior
- Engineer meaningful business metrics such as Loyalty Score and Value Score
- Identify high-value customer segments
- Measure promotional dependency
- Discover geographic growth opportunities
- Develop a retention-focused business strategy
- Build an executive dashboard for decision-makers

---

## Dataset Overview

The dataset contains approximately **3,900 customer records** with information related to:

- Customer demographics
- Purchase behavior
- Product preferences
- Geographic location
- Subscription status
- Payment methods
- Discount usage
- Purchase frequency
- Customer reviews

### Key Features

- Age
- Gender
- Item Purchased
- Category
- Purchase Amount (USD)
- Location
- Season
- Review Rating
- Subscription Status
- Discount Applied
- Previous Purchases
- Payment Method
- Frequency of Purchases

---

## Tech Stack

| Tool | Purpose |
|--------|---------|
| Python | Data Cleaning & Feature Engineering |
| Pandas | Data Manipulation |
| SQL | Customer Segmentation & Business Analysis |
| Power BI | Dashboard Development |
| Jupyter Notebook | Data Analysis Environment |

---

## Project Workflow

### 1. Data Cleaning & Preparation

- Removed inconsistencies
- Standardized categorical variables
- Prepared the dataset for analysis
- Structured data for SQL querying and dashboard development

### 2. Feature Engineering

Developed business-centric metrics to better evaluate customer behavior.

#### Loyalty Score

A custom metric designed using:

- Purchase frequency
- Subscription status
- Previous purchases
- Review ratings

#### Value Score

A customer value metric based on:

- Purchase amount
- Purchase history
- Customer engagement indicators

#### Promotional Dependency Flag

Classifies customers based on their dependence on discounts for purchasing decisions.

#### Retention Groups

Customers were segmented into:

- High Retention
- Medium Retention
- Low Retention

---

### 3. SQL-Based Business Analysis

SQL queries were designed to answer strategic business questions.

#### Customer Value Analysis

- What differentiates high-value customers from low-value customers?
- Which customer attributes are most associated with loyalty?

#### Product Category Analysis

- Which product categories contribute most to retention?
- Which categories underperform?

#### Geographic Analysis

- Which regions exhibit strong organic demand?
- Where should the company focus expansion efforts?

#### Promotional Dependency Analysis

- How dependent is customer demand on discounts?
- Which customers can be retained with reduced promotional spending?

#### Ideal Customer Profiling

- What does the most valuable customer look like?
- Which attributes should marketing teams target?

---

## Dashboard

A Power BI executive dashboard was developed to provide decision-makers with a comprehensive view of customer behavior and business performance.

### Dashboard Highlights

- Customer Value Distribution
- Loyalty vs Promotional Dependency Analysis
- Geographic Opportunity Assessment
- Product Category Performance Analysis
- Retention Segment Breakdown

> Add dashboard screenshots below after uploading to GitHub.

### Dashboard Preview

![Dashboard Screenshot 1](images/dashboard_1.png)

![Dashboard Screenshot 2](images/dashboard_2.png)

![Dashboard Screenshot 3](images/dashboard_3.png)

---

## Key Findings

### Customer Demographics

- The majority of customers belong to the **20–70 age group**
- Male customers significantly outnumber female customers

### Product Performance

#### Best Performing Categories

- Accessories
- Clothing

#### Underperforming Categories

- Footwear
- Outerwear

### Loyalty Insights

A significant segment of customers demonstrates:

- Strong loyalty
- Repeat purchase behavior
- Low dependence on discounts

This indicates an opportunity to reduce promotional spending without significantly affecting demand.

### Geographic Insights

#### Strong Market Presence

- California
- Idaho
- Illinois
- Montana

#### Growth Opportunities

- Rhode Island
- Arizona
- Kansas

### Customer Value Metrics

| Metric | Score |
|----------|--------|
| Average Loyalty Score | 0.5342 |
| Average Value Score | 0.5596 |

The customer base exhibits moderate loyalty and moderate value overall.

---

## Retention Strategy

### Promotional Sunset Plan

A phased discount reduction strategy was designed for highly loyal customers.

### Target Segment

Customers with:

- High Loyalty Score
- Active Subscription Status
- Frequent Purchase Behavior
- Strong Purchase History

### Rollout Timeline

| Month | Action |
|---------|---------|
| Month 1 | Reduce discounts by 25% |
| Month 2 | Reduce discounts by 50% |
| Month 3 | Reduce discounts by 75% |
| Month 4 | Replace discounts with loyalty benefits |

### Alternative Incentives

- VIP Access
- Priority Shipping
- Loyalty Rewards
- Exclusive Product Launches

### Success Metrics

- Repeat Purchase Frequency
- Loyalty Score
- Average Purchase Value
- Customer Churn Rate

---

## Ideal Customer Profile

The analysis suggests that an ideal customer typically:

- Has a Loyalty Score greater than 0.70
- Maintains an active subscription
- Purchases weekly or bi-weekly
- Has a strong purchase history
- Demonstrates low promotional dependency

---

## Business Impact

This project demonstrates how customer analytics can be leveraged to:

- Improve customer retention
- Identify high-value customer segments
- Reduce unnecessary discount expenditure
- Increase profitability
- Support data-driven strategic decision-making
- Build a scalable customer intelligence framework

---

## Repository Structure

```text
.
├── Cleaned_Data_without_feature_engineered_columns.xlsx
├── Final_Data.xlsx
├── project.ipynb
├── SQL_Questions.ipynb
├── Founder_Dashboard.pbix
├── Executive Summary.docx
├── Retention_Playbook.docx
└── README.md
```

---

## Skills Demonstrated

- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis (EDA)
- SQL Querying
- Customer Segmentation
- Business Intelligence
- Dashboard Development
- Strategic Analytics
- Data Storytelling
- Retention Strategy Design

---

## Authors

**Ayush Sinha**  
Mechanical Engineering, IIT Guwahati

**Shivam Nathani**  
Mechanical Engineering, IIT Guwahati

---

## Project Domain

**Customer Analytics • Business Intelligence • Customer Retention • SQL Analytics • Data-Driven Strategy • Power BI**
