# Customer Churn & Retention Analytics
### Analyzing Customer Behavior, Churn Patterns & Revenue at Risk

## 1. Project Overview

An end-to-end data analytics project focused on understanding customer churn in a subscription-based business.

The project uses Excel, MySQL, and Power BI to analyze customer behavior, identify churn patterns, evaluate subscription performance, and quantify monthly revenue at risk.

**Key Metrics:**

| KPI | Value |
|---|---:|
| Total Customers | 10,000 |
| Churned Customers | 2,875 |
| Churn Rate | 28.75% |
| Retention Rate | 71.25% |
| Monthly Revenue at Risk | ₹4.62M |

## 2. Business Problem Statement

Customer churn reduces recurring revenue and increases customer acquisition costs. The business needs to understand which customers are more likely to leave, why they churn, and which segments contribute the highest financial risk.

This project analyzes customer and subscription data to identify churn patterns and provide data-driven retention recommendations.

## 3. Project Objectives

- Measure customer churn and retention performance.
- Identify high-churn customer segments.
- Analyze subscription, service usage, and customer satisfaction patterns.
- Identify major reasons for customer attrition.
- Quantify monthly revenue at risk.
- Develop an interactive dashboard for business decision-making.

## 4. Business Questions

1. What are the overall churn and retention rates?
2. Which customer segments have higher churn?
3. How does churn vary across subscription plans and contract types?
4. Which tenure groups experience higher churn?
5. How does service usage relate to customer churn?
6. What are the major reasons for customer attrition?
7. Which subscription plans generate the highest revenue?
8. Which payment methods show different churn patterns?
9. How much monthly revenue is at risk?
10. Which regions and customer segments have the highest revenue exposure?
11. How do marketing campaigns perform?

## 5. Dataset Information

The project uses a simulated relational dataset representing a subscription-based business.

The dataset contains **Eight** main analytical tables covering :

- Customers
- Subscriptions
- Transactions
- Service Usage
- Support Tickets
- Customer Feedback
- Churn History
- Marketing Campaigns

**Note:** The larger dataset was used for Excel and Power BI analysis, while a smaller representative dataset was used for MySQL query execution due to local import limitations.

## 6. Tools & Technologies

| Tool | Application |
|---|---|
| Excel | Data cleaning, validation, PivotTables, EDA and KPI calculations |
| MySQL | Business analysis using joins, aggregations, CTEs and window functions |
| Power Query | Data transformation |
| Power BI | Data modeling and interactive dashboards |
| DAX | KPI calculations and analytical measures |

## 7. Project Workflow

1. Business Understanding
2. Data Exploration
3. Data Cleaning and Validation
4. Exploratory Data Analysis using Excel
5. Business Analysis using MySQL
6. Data Transformation using Power Query
7. Data Modeling in Power BI
8. KPI Development using DAX
9. Dashboard Development
10. Insights and Business Recommendations

## 8. Data Cleaning & Preparation

Excel was used to prepare and validate the dataset.

**Cleaning Activities:**

- Identified and removed duplicate records where applicable.
- Handled missing values.
- Standardized inconsistent city and category names.
- Identified unrealistic age values.
- Corrected date and numeric data types.
- Checked categorical consistency.

## 9. Exploratory Data Analysis (EDA)

Excel PivotTables were used to investigate churn patterns across different business dimensions.

**Analysis Performed:**

- Churn by Region and Customer Segment
- Churn by Subscription Plan and Contract Type
- Churn by Tenure Group and Service Usage
- Churn by Payment Method
- Churn by Customer Satisfaction and Sentiment
- Churn Reasons
- Revenue at Risk by Segment
- Monthly Churn Trends
- Marketing Campaign Performance

## 10. SQL Analysis

MySQL was used to answer 19 business questions to derive customer, revenue, and retention insights.


**SQL Concepts Applied:**

- Joins
- Aggregate Functions
- GROUP BY and ORDER BY
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- Ranking

**Analysis Performed:**

1. **Customer Overview:** Analyzed total customers, active and inactive customers, and customer distribution across segments and regions.
2. **Customer Demographics:** Calculated average annual income across customer segments.
3. **Churn Analysis:** Calculated the overall churn rate and identified the customer segment with the highest churn rate.
4. **Subscription Revenue Analysis:** Identified the highest-revenue subscription plan and calculated average monthly fees for each plan.
5. **Payment Analysis:** Identified payment methods with the highest number of failed transactions.
6. **Customer Support Analysis:** Calculated the average number of support tickets per customer.
7. **Service Usage Analysis:** Compared churn rates across low, medium, and high service-usage levels.
8. **Churn Reason Analysis:** Identified the top five reasons for customer attrition.
9. **Customer Satisfaction Analysis:** Identified the region with the highest average customer satisfaction.
10. **Customer Revenue Analysis:** Identified the top five customers by net revenue, including their subscription plans and regions.
11. **Revenue Ranking:** Ranked subscription plans based on total revenue using SQL window functions.
12. **Regional Revenue Risk:** Identified the top three regions with the highest revenue at risk from churned customers.
13. **High-Value Churned Customers:** Identified churned customers whose pre-churn revenue exceeded the overall average revenue.

**Limitation:** A smaller representative dataset was used for SQL execution and validation because of MySQL Workbench import limitations. SQL results should not be interpreted as results from the complete dataset.

## 11. Dashboard & Visualizations

An interactive Power BI dashboard was developed to monitor customer retention performance.

**Key KPIs:**

- Total Customers
- Churned Customers
- Churn Rate
- Retention Rate
- Monthly Revenue at Risk

**Visualizations:**

- Monthly Churn Trend
- Churn Rate by Customer Segment
- Churn by Customer Sentiment
- Churn Rate by Tenure Group
- Monthly Revenue at Risk by Segment
- Top Reasons for Churn
- Redemption Rate by Campaign Type

**Interactive Filters:**

- Region
- Subscription Plan
- Payment Method
- Churn Year

The dashboard uses a relational data model connecting customer, subscription, transaction, usage, support, feedback, and churn information.

## 12. Key Insights & Findings

- The analyzed customer base contains 10,000 customers.
- 2,875 customers have churned, resulting in a 28.75% churn rate.
- The overall retention rate is 71.25%.
- Churn patterns vary across customer segments and service-usage levels.
- Customer churn reasons highlight areas requiring service and experience improvements.
- Approximately ₹4.62M in monthly revenue is at risk.
- Regional revenue exposure differs across locations.

## 13. Business Recommendations

| Area | Recommendation |
|---|---|
| High-Churn Segments | Develop targeted retention campaigns. |
| Customer Engagement | Monitor low-engagement customers proactively. |
| Churn Reasons | Address underlying service and customer-experience issues. |
| High-Value Customers | Prioritize retaining customers contributing significant recurring revenue. |
| Regional Risk | Focus on regions with higher churn and revenue exposure. |
| Failed Payments | Investigate payment failures and provide proactive support. |

## 14. Project Outcomes

- Analyzed customer retention performance across multiple business dimensions.
- Identified customer churn patterns and financial exposure.
- Quantified ₹4.62M in monthly revenue at risk.
- Performed business-focused SQL analysis.
- Developed an interactive Power BI dashboard with DAX-based KPIs.
- Translated analytical findings into actionable business recommendations.

*These are analytical outcomes from a simulated dataset, not measured improvements in an actual business.*

## 15. Limitations & Assumptions

- The project uses a simulated dataset and does not represent actual company performance.
- A smaller representative dataset was used for SQL execution due to local import limitations.
- SQL sample results may differ from full-dataset results.
- The analysis identifies relationships and patterns but does not establish causation.
- External factors such as competitor pricing and market conditions are not included.
- The project focuses on descriptive and diagnostic analytics, not predictive modeling.

## 16. Future Improvements

- Develop a predictive churn model using Python and machine learning.
- Build customer-level churn risk scores.
- Perform Customer Lifetime Value (CLV) analysis.
- Implement automated Power BI reporting and alerts.
- Conduct cohort analysis to understand long-term retention patterns.
- Develop advanced customer segmentation.

**Tools:** Excel | MySQL | Power Query | Power BI | DAX
