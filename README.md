# Customer Cohort & Churn Analytics Dashboard

A data analytics project focused on understanding customer churn, retention behavior, tenure cohorts, contract types, and payment methods using the IBM Telco Customer Churn dataset.

The project transforms raw customer data into meaningful business insights through Python data analysis and an interactive Power BI dashboard.

## Project Overview

Customer churn is a major challenge for subscription-based businesses. This project analyzes customer behavior to identify churn patterns, understand retention trends, and highlight customer segments that require targeted retention strategies.

**Main objectives:**
- Analyze overall customer churn and retention.
- Perform tenure-based cohort analysis.
- Identify high-risk customer segments.
- Compare churn across contract types and payment methods.
- Analyze monthly charges and customer tenure.
- Develop an interactive Power BI dashboard.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and analysis |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Colab | Python development |
| Power BI | Interactive dashboard |
| DAX | KPI calculations |
| Git & GitHub | Version control and documentation |

## Dataset Information

**Dataset:** IBM Telco Customer Churn

| Attribute | Details |
|---|---:|
| Total Records | 7,043 |
| Original Columns | 21 |
| Duplicate Records | 0 |
| Duplicate Customer IDs | 0 |
| Missing TotalCharges | 11 |
| Final Records | 7,043 |
| Final Columns | 22 |

The dataset contains customer demographics, account information, subscribed services, contract details, payment methods, charges, tenure, and churn status.

## Data Cleaning & Preparation

The following data preparation operations were performed:

1. Loaded the original CSV dataset using Pandas.
2. Checked dataset dimensions and column data types.
3. Identified duplicate records and duplicate Customer IDs.
4. Identified 11 missing values in `TotalCharges`.
5. Converted `TotalCharges` from object to numeric.
6. Filled missing `TotalCharges` values with zero because all 11 affected customers had zero tenure and were not churned.
7. Created a new `Tenure Cohort` column.
8. Validated the cleaned dataset.

**Final cleaned dataset:** 7,043 rows × 22 columns.

## Tenure Cohort Analysis

Customers were segmented into six tenure groups:

- 0–12 Months
- 13–24 Months
- 25–36 Months
- 37–48 Months
- 49–60 Months
- 61–72 Months

### Cohort Churn Results

| Tenure Cohort | Total Customers | Churned | Churn Rate |
|---|---:|---:|---:|
| 0–12 Months | 2,186 | 1,037 | 47.44% |
| 13–24 Months | 1,024 | 294 | 28.71% |
| 25–36 Months | 832 | 180 | 21.63% |
| 37–48 Months | 762 | 145 | 19.03% |
| 49–60 Months | 832 | 120 | 14.42% |
| 61–72 Months | 1,407 | 93 | 6.61% |

## Key Performance Indicators (KPIs)

The dashboard includes the following KPIs:

- Total Customers
- Churned Customers
- Retained Customers
- Churn Rate
- Retention Rate
- Average Tenure
- Average Monthly Charges

### Overall Customer Metrics

| KPI | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Churn Rate | 26.54% |
| Retention Rate | 73.46% |
| Average Tenure | 32.37 Months |

## Power BI Dashboard Features

The interactive dashboard includes:

1. Churn Rate by Tenure Cohort
2. Churn Rate by Contract Type
3. Churned Customers by Tenure Cohort
4. Customer Churn Distribution
5. Average Customer Tenure by Contract Type
6. Average Monthly Charges by Contract Type
7. Churn Rate by Payment Method
8. Churn Rate by Senior Citizen Status
9. Average Monthly Charges — Churned vs Retained

### Interactive Filters

- Tenure Cohort
- Contract Type
- Payment Method
- Internet Service
- Gender

## Key Business Insights

**1. High First-Year Churn**

Customers in the 0–12 month cohort have the highest churn rate at 47.44%. Early customer engagement and onboarding improvements should be a priority.

**2. Long-Term Customer Retention**

The 61–72 month cohort has the lowest churn rate at 6.61%, indicating stronger retention among long-term customers.

**3. Contract Type Matters**

Month-to-month customers have a substantially higher churn rate (42.71%) than customers with one-year (11.27%) and two-year contracts (2.83%).

**4. Payment Method Risk**

Electronic check customers have the highest churn rate among the analyzed payment methods.

**5. Customer Retention Opportunity**

Businesses can improve retention through early-stage customer engagement, service quality improvements, targeted offers, and suitable long-term contract incentives.

## Project Workflow

```text
Raw Dataset
    |
    v
Data Loading & Exploration
    |
    v
Data Cleaning & Preparation
    |
    v
Exploratory Data Analysis
    |
    v
Tenure Cohort Analysis
    |
    v
Churn & Retention Analysis
    |
    v
Power BI Dashboard
    |
    v
Business Insights & Recommendations
```

## Repository Structure

```text
Customer-Cohort-Churn-Analytics/
│
├── Dataset/
│   ├── telco_customer_churn.csv
│   └── Telco_Customer_Churn_Cleaned.csv
│
├── Notebooks/
│   └── Customer_Churn_Analysis.ipynb
│
├── Analysis/
│   ├── Cohort_Churn_Analysis.csv
│   ├── Contract_Churn_Analysis.csv
│   └── Payment_Churn_Analysis.csv
│
├── Dashboard/
│   └── Customer_Cohort_Churn_Dashboard.pbix
│
├── Screenshots/
│   └── dashboard-preview.png
│
└── README.md
```

*This is a suggested repository structure. Include only files that are actually available in your project.*

## How to Run the Project

### Python Analysis

1. Clone this repository.
2. Open the project notebook in Google Colab or Jupyter Notebook.
3. Upload the Telco Customer Churn dataset.
4. Run the notebook cells sequentially.
5. Export the cleaned dataset and analysis tables.

### Power BI Dashboard

1. Open Power BI Desktop.
2. Import `Telco_Customer_Churn_Cleaned.csv`.
3. Verify column data types.
4. Create the required DAX measures.
5. Build and interact with the dashboard.
6. Save the report as a `.pbix` file.

## Expected Outcomes

This project demonstrates practical skills in:

- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Customer segmentation
- Cohort analysis
- Churn and retention measurement
- Data visualization
- DAX calculations
- Interactive dashboard development
- Business insight generation

## Conclusion

The analysis highlights that customer churn is concentrated among newer customers, particularly those on month-to-month contracts. The findings can help businesses prioritize early customer engagement, improve retention strategies, and make data-driven decisions.

---

**Project:** Customer Cohort & Churn Analytics  
**Domain:** Data Analytics | Customer Retention | Business Intelligence  
**Tools:** Python | Pandas | Matplotlib | Seaborn | Power BI | DAX  
**Dataset:** IBM Telco Customer Churn
