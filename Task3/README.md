# Telco Customer Churn Analysis & Retention Dashboard

## Project Overview

This project focuses on analyzing customer churn behavior using the **IBM Telco Customer Churn Dataset**. The objective is to understand why customers leave telecom services, identify high-risk customer segments, and develop data-driven strategies to improve customer retention.

The analysis examines customer tenure, contract types, payment methods, monthly charges, and internet services to identify patterns associated with customer churn.

Python is used for data cleaning, exploratory data analysis, customer segmentation, and cohort retention analysis. Power BI is used to develop an interactive dashboard for visualizing key churn metrics and business insights.

## Project Objectives

- Calculate the overall customer churn rate.
- Analyze customer retention across different tenure cohorts.
- Compare churn rates across contract types.
- Identify payment methods associated with higher churn.
- Analyze the relationship between monthly charges and customer churn.
- Identify high-risk customer segments.
- Develop a cohort retention matrix.
- Provide strategic recommendations to improve customer retention.

## Dataset

**Dataset:** IBM Telco Customer Churn Dataset

**Source:** [Download Telco Customer Churn Dataset](https://www.datheon.in/datasets/telco_customer_churn.csv)

The dataset contains customer information, including:

- Customer ID
- Gender and Senior Citizen status
- Tenure
- Contract Type
- Payment Method
- Monthly Charges
- Total Charges
- Internet Service
- Tech Support
- Churn Status

The dataset contains **7,043 customer records**.

## Tools & Technologies Used

- **Python:** Data analysis and preprocessing
- **Pandas & NumPy:** Data cleaning and manipulation
- **Matplotlib & Seaborn:** Data visualization
- **Jupyter Notebook:** Analysis and documentation
- **Power BI Desktop:** Interactive dashboard development
- **Excel:** Data inspection and supporting analysis
- **GitHub:** Project documentation and version control

## Project Workflow

### 1. Data Loading and Exploration
- Imported the Telco Customer Churn dataset using Pandas.
- Examined dataset dimensions and column names.
- Checked data types, statistical summaries, missing values, and duplicate records.

### 2. Data Cleaning and Preprocessing
- Converted the TotalCharges column into numeric format.
- Handled missing values by replacing invalid TotalCharges values with 0.
- Verified missing values after preprocessing.

### 3. Overall Churn Analysis
Calculated the baseline churn rate using:

Churn Rate (%) = (Churned Customers / Total Customers) × 100

### 4. Tenure Cohort Analysis
Grouped customers into six tenure categories:

- 0–12 Months
- 13–24 Months
- 25–36 Months
- 37–48 Months
- 49–60 Months
- 61–72 Months

Calculated customer counts, churn rates, and retention rates for each cohort.

### 5. Contract Type Analysis
Analyzed churn behavior across:
- Month-to-Month
- One Year
- Two Year

Compared customer churn rates across different contract types.

### 6. Payment Method Analysis
Examined churn patterns across different payment methods to identify payment-related risk segments.

### 7. Monthly Charges Analysis
Analyzed average monthly charges for churned and retained customers. Grouped customers into monthly charge categories to understand the relationship between pricing and churn.

### 8. High-Risk Customer Identification
Identified customers using Fiber Optic Internet without Tech Support and calculated their churn rate.

### 9. Cohort Retention Matrix
Created a retention matrix using tenure cohorts and contract types. Visualized customer retention percentages through a heatmap.

### 10. Power BI Dashboard
Developed a Power BI dashboard to present key customer churn metrics, customer segments, and retention insights in an interactive format.

## Key Business Findings

### 1. Overall Customer Churn
- Total Customers: 7,043
- Churned Customers: 1,869
- Overall Churn Rate: 26.54%

### 2. Tenure-Based Churn
- Customers with 0–12 months of tenure have the highest churn rate of 47.44%.
- Customers with 61–72 months of tenure have the lowest churn rate of 6.61%.
- Customer retention improves as tenure increases.

### 3. Contract Type
- Month-to-Month: 42.71% churn rate.
- One Year: 11.27% churn rate.
- Two Year: 2.83% churn rate.

Longer-term contracts are associated with better customer retention.

### 4. Payment Method
- Electronic Check: 45.29% churn rate.
- Mailed Check: 19.11% churn rate.
- Bank Transfer (Automatic): 16.71% churn rate.
- Credit Card (Automatic): 15.24% churn rate.

Electronic Check customers represent a significant churn-risk segment.

### 5. Monthly Charges
- Average monthly charges of churned customers: $74.44.
- Average monthly charges of retained customers: $61.27.
- Higher monthly charge categories show comparatively higher churn rates.

### 6. High-Risk Customer Segment
- High-Risk Customers: 2,230
- Segment: Fiber Optic Internet users without Tech Support.
- Churn Rate: 49.37%.

This segment requires targeted customer retention strategies.

## Business Recommendations

1. **Improve First-Year Retention:** Introduce onboarding programs, welcome offers, and regular customer follow-ups during the first 12 months.

2. **Encourage Long-Term Contracts:** Provide discounts, loyalty benefits, and bundled offers to encourage month-to-month customers to choose longer-term contracts.

3. **Optimize Payment Methods:** Encourage customers using Electronic Check payments to consider automatic payment options.

4. **Improve Fiber Optic Support:** Offer proactive troubleshooting and technical support packages to Fiber Optic customers without Tech Support.

5. **Review Pricing Strategies:** Introduce suitable service bundles and personalized discounts for customers with higher monthly charges.

6. **Monitor Customer Churn:** Regularly track churn and retention metrics to identify customers who may be at risk of leaving.

## Expected Deliverables

- Python Jupyter Notebook containing data cleaning, analysis, and visualizations.
- Power BI interactive customer churn dashboard.
- Cohort retention matrix visualization.
- Customer churn analysis and business findings.
- Strategic customer retention recommendations.

## Project Conclusion

The analysis identifies important factors associated with customer churn, including shorter tenure, month-to-month contracts, Electronic Check payments, higher monthly charges, and specific service combinations.

The overall churn rate is 26.54%, while the identified high-risk segment of Fiber Optic customers without Tech Support has a churn rate of 49.37%.

These findings highlight the importance of improving first-year customer engagement, encouraging long-term contracts, enhancing technical support, and monitoring customer behavior.

This project demonstrates how Python and Power BI can be used together to transform customer data into meaningful business insights and support data-driven customer retention strategies.
