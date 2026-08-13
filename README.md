# 📊 Telecom Customer Churn Dashboard

## Overview

This project presents an interactive Customer Churn Analysis Dashboard built using Power BI. The dashboard helps business stakeholders understand customer attrition patterns, identify churn drivers, and develop effective retention strategies.


## Dashboard Overview

<img width="1113" height="716" alt="image" src="https://github.com/user-attachments/assets/1349a6d7-d23b-430e-b14e-0c385f9869c6" />


## Objectives

- Analyze customer churn behavior.
- Identify key churn reasons.
- Evaluate demographic impact on churn.
- Understand geographic churn distribution.
- Measure revenue loss from churned customers.
- Support data-driven retention decisions.

---

## Dashboard Features

### KPI Cards
The dashboard provides high-level business metrics:

- Total Customers: 6,687
- Churned Customers: 1,796
- Total Charges: $7.25M
- Average Age: 47.45
- Overall Churn Rate: 26.86%

---

### Churn Reason Analysis

Visualizes the Top 10 Reasons for Customer Churn.

Key examples:

- Competitor offered better devices
- Competitor offered better deals
- Attitude of support representatives
- Price-related concerns
- Customer dissatisfaction

Business Value:

- Identifies major causes of customer loss.
- Helps prioritize retention initiatives.

---

### Geographic Churn Analysis

Displays churn distribution by state using a map visualization.

Insights:

- Detect high-risk locations.
- Compare churn levels across regions.
- Support regional retention campaigns.

---

### Churn Category Breakdown

Segments churn into categories such as:

- Competitor
- Attitude
- Price
- Dissatisfaction
- Other

Benefits:

- Better understanding of churn patterns.
- Easier root-cause analysis.

---

### Customer Service Call Impact

Analyzes churn rate against customer service call frequency.

Key Insight:

Customers with a higher number of support interactions show significantly higher churn rates.

Business Impact:

- Improve customer support quality.
- Detect dissatisfaction earlier.

---

### Contract Type and Gender Analysis

Compares churn rates across:

- Monthly Contracts
- Yearly Contracts

and customer groups.

Insights:

- Monthly subscribers are more likely to churn.
- Long-term contracts generally improve retention.

---

### Age-Based Churn Analysis

Shows:

- Total Customers by Age Group
- Churn Rate by Age Group

Benefits:

- Identify vulnerable age segments.
- Design targeted marketing campaigns.

---

### Monthly Charge Analysis

Compares:

- Average Monthly Charges
- Churn Rate

Key Finding:

Pricing patterns can strongly influence customer retention behavior.

---

## Dataset

The dataset contains customer-related information including:

- Customer ID
- Age
- Gender
- State
- Contract Type
- Monthly Charges
- Total Charges
- Customer Service Calls
- Churn Status
- Churn Category
- Churn Reason

---

## Tools & Technologies

- Power BI
- Power Query
- DAX
- Data Modeling
- Data Visualization

---

## Project Workflow

### 1. Data Collection
Import customer churn dataset.

### 2. Data Cleaning
- Handle missing values
- Remove duplicates
- Standardize categories
- Validate data types

### 3. Data Transformation
- Create derived columns
- Build relationships
- Prepare analytical model

### 4. DAX Measures

Examples:

```DAX
Total Customers = COUNT(Customer[CustomerID])

Churned Customers =
CALCULATE(
    COUNT(Customer[CustomerID]),
    Customer[Churn]="Yes"
)

Churn Rate =
DIVIDE(
    [Churned Customers],
    [Total Customers]
)
```

### 5. Dashboard Development
Build:

- KPI Cards
- Bar Charts
- Treemap
- Map Visual
- Line Charts
- Gauge Chart
- Comparative Visuals

### 6. Business Insights
Identify churn drivers and recommend retention actions.

---

## Key Findings

- Over one-quarter of customers have churned.
- Competitor-related factors are the leading churn driver.
- Frequent customer service calls correlate with higher churn.
- Monthly contract customers churn more often than yearly contract customers.
- Certain age groups display significantly higher churn rates.

---

## Future Improvements

- Churn prediction using Machine Learning.
- Customer segmentation.
- Retention recommendation engine.
- Real-time data refresh.
- Advanced forecasting models.

---

## Repository Structure

```text
telecom-customer-churn-dashboard/
│
├── Dataset/
│   └── customer_churn.csv
│
├── PowerBI/
│   └── Customer_Churn_Dashboard.pbix
│
├── Assets/
│   └── dashboard_screenshot.png
│
├── DAX/
│   └── measures.sql
│
└── README.md
```

---

## Dashboard Preview

Customer Churn Analysis Dashboard built in Power BI featuring customer demographics, churn drivers, geographic insights, revenue metrics, and retention analysis.

## 👨‍💻 Author

**Hamsa Hossam Ahmed**

AI & Data science Student, Passionate Data Analyst specializing in Power BI, SQL, Excel, and Business Intelligence solutions. Focused on transforming business data into actionable insights through interactive dashboards and analytics.
