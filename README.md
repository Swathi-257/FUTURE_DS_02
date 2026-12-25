# FUTURE_DS_02
Customer Retention &amp; Churn Analysis using Power BI to identify churn patterns, analyze customer behavior, and generate actionable retention strategies.
# Customer Retention & Churn Analysis
### Future Interns – Data Science & Analytics Internship 2026 | Task 2

## Project Overview

Customer retention is an important factor in the growth and profitability of subscription-based businesses. Understanding why customers leave helps organizations improve their services, strengthen customer relationships and reduce revenue loss.

This project focuses on analyzing customer churn patterns using the **Telco Customer Churn Dataset**. Microsoft Power BI is used to clean, transform, analyze and visualize customer subscription data through an interactive dashboard.

The project aims to identify customer segments associated with higher churn, understand customer tenure patterns and provide actionable recommendations to improve customer retention.

## Problem Statement

Subscription-based businesses often face challenges in retaining customers. Customer churn can negatively affect revenue, customer relationships and long-term business growth.

The objective of this project is to analyze customer data and answer the following questions:

- What percentage of customers have left the service?
- Which customer segments have higher churn?
- How does contract type influence churn patterns?
- How is customer tenure associated with churn?
- Which internet service categories show higher churn?
- What actions can businesses take to improve customer retention?

## Project Objectives

- Clean and organize customer subscription data.
- Analyze customer churn and retention rates.
- Identify customer segments associated with higher churn.
- Examine the relationship between contract type and churn.
- Understand customer tenure patterns.
- Analyze monthly revenue associated with churned customers.
- Develop an interactive Power BI dashboard.
- Generate actionable business recommendations.

## Dataset Description

**Dataset:** Telco Customer Churn Dataset

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn

The dataset contains customer information, subscription details, service usage, billing information and churn status.

### Important Dataset Columns

| Column | Description |
|---|---|
| customerID | Unique customer identifier |
| gender | Customer gender |
| SeniorCitizen | Indicates whether the customer is a senior citizen |
| Partner | Whether the customer has a partner |
| Dependents | Whether the customer has dependents |
| tenure | Number of months the customer has stayed |
| PhoneService | Phone service subscription status |
| InternetService | Type of internet service |
| Contract | Customer contract type |
| PaymentMethod | Customer payment method |
| MonthlyCharges | Monthly charges paid by the customer |
| TotalCharges | Total charges accumulated |
| Churn | Indicates whether the customer left the service |

## Tools and Technologies Used

- **Microsoft Power BI Desktop** – Dashboard development and data visualization.
- **Power Query** – Data cleaning and preprocessing.
- **DAX (Data Analysis Expressions)** – KPI calculations and analytical measures.
- **GitHub** – Project documentation and version control.

## Data Cleaning and Preprocessing

Data cleaning and preprocessing were performed using Power Query in Microsoft Power BI.

The major operations include:

1. Dataset inspection and column verification.
2. Checking and correcting data types.
3. Applying Trim and Clean operations to text fields.
4. Verifying duplicate customer IDs.
5. Inspecting blank values in the TotalCharges column.
6. Checking missing values and conversion errors.
7. Analyzing Column Quality, Column Distribution and Column Profile.
8. Validating important categorical and numerical values.

These operations help improve data consistency and prepare the dataset for reliable analysis.

## Key Performance Indicators (KPIs)

The following KPIs are used to evaluate customer retention and churn performance.

| KPI | Description |
|---|---|
| Total Customers | Total number of unique customers |
| Churned Customers | Number of customers who left the service |
| Retained Customers | Number of customers who continued using the service |
| Churn Rate | Percentage of customers who left |
| Retention Rate | Percentage of customers who stayed |
| Average Tenure | Average duration of customer subscription |
| Monthly Revenue Lost | Monthly charges associated with churned customers |

### DAX Measures

**Total Customers**
```dax
Total Customers =
DISTINCTCOUNT(Telco[customerID])
```

**Churned Customers**
```dax
Churned Customers =
CALCULATE(
    [Total Customers],
    Telco[Churn] = "Yes"
)
```

**Retained Customers**
```dax
Retained Customers =
CALCULATE(
    [Total Customers],
    Telco[Churn] = "No"
)
```

**Churn Rate**
```dax
Churn Rate =
DIVIDE(
    [Churned Customers],
    [Total Customers],
    0
)
```

**Retention Rate**
```dax
Retention Rate =
DIVIDE(
    [Retained Customers],
    [Total Customers],
    0
)
```

**Average Tenure**
```dax
Average Tenure =
AVERAGE(Telco[tenure])
```

**Monthly Revenue Lost**
```dax
Monthly Revenue Lost =
CALCULATE(
    SUM(Telco[MonthlyCharges]),
    Telco[Churn] = "Yes"
)
```

*Note: Adjust the table and column names in these formulas if they differ in your Power BI model. Format Churn Rate and Retention Rate as percentages.*

## Power BI Dashboard

The interactive dashboard presents customer retention and churn performance through KPI cards, charts and slicers.

### Dashboard Visualizations

1. **Customer Churn Distribution** – Displays the proportion of churned and retained customers.
2. **Churn by Contract Type** – Compares churn across different contract categories.
3. **Churn by Customer Tenure** – Examines how churned customer counts vary across tenure periods.
4. **Churn by Internet Service** – Compares churn patterns across internet service categories.

### Interactive Filters

The dashboard includes slicers for:

- Gender
- Contract Type
- Internet Service
- Payment Method
- Senior Citizen Status

### Dashboard Preview

![Customer Retention and Churn Dashboard](Screenshots/05_dashboard.png)

### KPI Analysis

![Customer Retention KPI Cards](Screenshots/04_kpi_measures.png)

## Business Insights

The dashboard is designed to help identify patterns and characteristics associated with customer churn.

The following findings will be documented based on the actual Power BI analysis:

1. **Customer Churn Pattern:** [Add your actual churn rate and key observation.]
2. **Contract Analysis:** [Add the contract category with the highest churn rate and its value.]
3. **Customer Tenure:** [Add your observation about churn across tenure groups.]
4. **Internet Service Analysis:** [Add the service category associated with higher churn.]
5. **Revenue Impact:** [Add the monthly charges associated with churned customers.]

### Business Insights Visualization

![Business Insights from Churn Analysis](Screenshots/06_business_insights.png)

## Business Recommendations

Based on the patterns identified through the analysis, businesses can consider the following strategies:

- **Customer Loyalty Programs:** Introduce rewards and benefits to encourage long-term subscriptions.
- **Contract Optimization:** Offer suitable incentives to encourage customers to consider longer-term contracts.
- **Improved Onboarding:** Provide better onboarding assistance, especially during the initial subscription period.
- **Targeted Retention Campaigns:** Focus retention efforts on customer segments associated with higher churn.
- **Service Improvement:** Monitor customer feedback and service quality to identify potential dissatisfaction.
- **Revenue Monitoring:** Track revenue exposure associated with customer churn and evaluate retention initiatives.

These are potential business strategies; their effectiveness should be evaluated using actual customer feedback and business outcomes.

## Project Structure

```text
FUTURE_DS_02/
│
├── Dataset/
│   └── Telco-Customer-Churn.csv
│
├── Dashboard/
│   └── FUTURE_DS_02.pbix
│
├── Screenshots/
│   ├── 01_dataset.png
│   ├── 02_data_cleaning.png
│   ├── 03_column_profile.png
│   ├── 04_kpi_measures.png
│   ├── 05_dashboard.png
│   └── 06_business_insights.png
│
├── Report/
│   └── Project_Report.pdf
│
└── README.md
```

## Project Deliverables

- Cleaned customer churn dataset.
- Power BI dashboard (`.pbix`).
- KPI calculations using DAX.
- Data cleaning and preprocessing documentation.
- Business insights and recommendations.
- Project report in PDF format.
- GitHub project documentation.

## Learning Outcomes

Through this project, I developed practical experience in:

- Customer retention and churn analysis.
- Data cleaning and preprocessing using Power Query.
- KPI development using DAX.
- Customer segmentation and comparative analysis.
- Interactive dashboard development using Power BI.
- Business insight generation and data-driven recommendations.
- Communicating analytical findings through visualizations.

## Internship Information

**Organization:** Future Interns

**Internship Domain:** Data Science & Analytics

**Internship Year:** 2026

**Task:** Task 2 – Customer Retention & Churn Analysis

**LinkedIn:** https://www.linkedin.com/company/future-interns/

## Conclusion

This project demonstrates how customer subscription data can be analyzed to understand churn patterns and support customer retention strategies.

By combining Power Query, DAX and Power BI visualizations, the project transforms customer data into meaningful business insights that can help organizations make informed decisions and improve long-term customer relationships.

---

**Project developed as part of the Future Interns Data Science & Analytics Internship – 2026.**
