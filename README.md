# CAPSTONE-PROJECT
# Budget Allocation Optimization & Performance Analytics

## Project Overview

**Project Title:** Budget Allocation Optimization & Performance Analytics  
**Domain:** Finance Analytics / Corporate Finance / Financial Planning & Analysis (FP&A)  
**Tools & Technologies:** Python, Pandas, NumPy, Matplotlib, Seaborn, MySQL, Power BI, Power Query, DAX, Google Colab

This project focuses on analyzing departmental budget allocations, actual expenses, spending forecasts, vendor transactions, project expenditure, and department performance.

The objective is to help management monitor budget utilization, identify overspending, evaluate forecast accuracy, understand expenditure patterns, and make data-driven financial decisions.

*Note: Apex Corporate Finance Solutions Pvt. Ltd. is used as an illustrative organization for this project.*

---

## 1. Business Problem

Organizations often face challenges in monitoring departmental budgets, controlling expenses, identifying budget overruns, and forecasting future spending.

When financial information is maintained across multiple datasets, management may find it difficult to identify spending patterns, compare approved budgets with actual expenses, and evaluate departmental performance.

This project addresses these challenges through data cleaning, SQL analysis, exploratory data analysis, and interactive Power BI dashboards.

## 2. Business Objectives

- Analyze departmental budget allocations and approvals.
- Compare approved budgets with actual expenses.
- Identify departments with high budget utilization and overspending.
- Analyze monthly expenditure trends.
- Evaluate forecast spending against actual expenses.
- Identify top vendors and projects based on expenditure.
- Monitor department performance against KPI targets.
- Provide actionable recommendations for better budget management.

## 3. Dataset Description

The project uses seven related CSV datasets.

| Dataset | Original Records | Columns |
|---|---:|---:|
| Budget Allocations | 240 | 9 |
| Department Performance | 240 | 8 |
| Departments | 10 | 4 |
| Expense Transactions | 12,035 | 12 |
| Projects | 60 | 9 |
| Spending Forecasts | 240 | 7 |
| Vendors | 120 | 6 |
| **Total** | **12,945** | |

The datasets contain information about departments, budgets, expenses, projects, vendors, forecasts, and performance indicators.

## 4. Project Workflow

The project follows these twelve stages:

1. Business Problem Identification
2. Understanding Business Requirements
3. Data Collection
4. Data Understanding
5. Data Cleaning
6. Data Validation
7. Exploratory Data Analysis (EDA)
8. Data Analysis
9. Dashboard and Chart Development
10. Business Insights Generation
11. Business Recommendations
12. Business Storytelling and Presentation

## 5. Python – Data Cleaning and EDA

Python was used in Google Colab to inspect, clean, validate, and analyze the seven datasets.

### Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn

### Data Cleaning Activities

- Inspected dataset structure and data types.
- Identified missing values and duplicate records.
- Removed exact duplicate records.
- Standardized text values and removed unwanted whitespace.
- Standardized payment methods and approval statuses.
- Handled missing expense categories using the value `Unspecified`.
- Converted date columns into appropriate date formats.
- Identified invalid transaction dates.
- Flagged negative and zero transaction amounts for review.
- Identified future-dated transactions.
- Checked duplicate transaction IDs.
- Validated department, project, and vendor references.
- Exported cleaned datasets and data quality reports.

### Data Quality Considerations

Records with unusual values were flagged for investigation rather than automatically deleted. This helps preserve potentially meaningful financial transactions, such as refunds, credits, and adjustments.

### Exploratory Data Analysis

The following analyses and visualizations were developed:

- Department-wise Requested vs Approved Budget
- Department-wise Actual Expenses
- Budget Utilization Analysis
- Monthly Expense Trends
- Expense Category Analysis
- Monthly Forecast vs Actual Expenses
- Top 10 Vendors by Expenditure
- Project-wise Expenditure Analysis
- Department KPI Target vs Actual Performance

### Python Deliverables

- Python cleaning script
- Seven cleaned CSV datasets
- Data quality audit report
- Data cleaning summary
- EDA charts and visualizations
- Expense transaction review flags

## 6. SQL – Database Management and Analysis

MySQL Workbench is used for database management and querying.

### Planned SQL Activities

- Create the Budget Analytics database.
- Import the seven datasets into staging tables.
- Create working tables for analysis.
- Inspect records, data types, and missing values.
- Identify duplicate records and transaction IDs.
- Standardize inconsistent text values.
- Validate primary and foreign key relationships.
- Join related tables for financial analysis.
- Analyze departmental budgets and expenses.
- Calculate budget variances and utilization.
- Analyze vendor and project expenditure.
- Compare forecast spending with actual expenses.

**Note:** Include the final SQL scripts, query outputs, and validation results in this repository after confirming their execution.

## 7. Power BI – Interactive Dashboard Development

Power BI was used to develop interactive dashboards for financial performance monitoring and decision-making.

### Dashboard 1: Executive Summary

**Purpose:** Provide an overall view of organizational financial performance.

Key KPIs:
- Total Approved Budget
- Total Actual Expenses
- Budget Variance
- Budget Utilization %

Visualizations:
- Monthly Expense Trend
- Department-wise Budget vs Actual
- Expense Category Distribution

### Dashboard 2: Departmental Budget Analysis

**Purpose:** Evaluate budget allocation and spending across departments.

Key KPIs:
- Approved Budget
- Actual Expenses
- Remaining Budget
- Budget Utilization %

Visualizations:
- Requested vs Approved Budget by Department
- Actual Expenses by Department
- Department-wise Budget Utilization
- Department Budget Analysis Matrix

### Dashboard 3: Expense & Vendor Analysis

**Purpose:** Analyze transaction patterns, expense categories, vendors, and projects.

Key KPIs:
- Total Transactions
- Total Actual Expenses
- Approved Expenses
- Pending Expenses

Visualizations:
- Expense Category Distribution
- Top 10 Vendors by Expenditure
- Payment Method Analysis
- Project-wise Expenditure
- Approval Status Analysis

### Dashboard 4: Forecast & Performance Analysis

**Purpose:** Compare forecast spending with actual expenses and evaluate departmental performance.

Key KPIs:
- Total Forecast Spend
- Total Actual Expenses
- Forecast Variance
- Forecast Accuracy %

Visualizations:
- Monthly Actual vs Forecast Trend
- Department-wise Actual vs Forecast
- KPI Target vs Actual
- Department Forecast Performance Matrix
- Budget Utilization Gauge

### Power BI Features

- DAX measures and calculated columns
- Interactive slicers and filters
- KPI cards
- Conditional formatting
- Drill-down analysis
- Department-level comparisons
- Monthly trend analysis

## 8. Key Business Questions

The project addresses the following questions:

1. Are departments spending within their approved budgets?
2. Which departments have the highest expenditure?
3. Which departments are exceeding their approved budgets?
4. What is the overall budget utilization percentage?
5. How much budget remains available?
6. Which months show the highest expenditure?
7. Which expense categories contribute most to total spending?
8. How accurately do forecasts predict actual expenses?
9. Which vendors receive the highest payments?
10. Which projects have the highest expenditure?
11. How many transactions are pending approval?
12. Are departments achieving their KPI targets?
13. How can the organization optimize future budget allocation?

## 9. Business Insights

The dashboards are designed to help management identify:

- Departments with high budget utilization.
- Budget overruns and spending variances.
- Monthly expenditure patterns.
- Expense categories contributing significantly to spending.
- Vendors and projects with high expenditure.
- Differences between forecast and actual spending.
- Departmental performance against KPI targets.
- Areas requiring improved financial monitoring.

*Final numerical findings and department/vendor rankings should be added after validating the completed dashboard results.*

## 10. Business Recommendations

Based on the analysis, management can consider the following actions:

- Review departmental budgets regularly.
- Investigate departments with utilization above 100%.
- Introduce monthly expense monitoring.
- Improve forecast accuracy using historical spending patterns.
- Review high-value vendor payments.
- Monitor project-level expenditure.
- Strengthen expense approval procedures.
- Set alerts for budget overruns.
- Align future budget allocations with departmental performance.

## 11. Expected Business Benefits

- Improved budget visibility.
- Better financial planning and control.
- Early identification of overspending.
- Improved forecast monitoring.
- Better vendor and project expenditure tracking.
- Data-driven budget allocation decisions.
- Increased accountability across departments.

## 12. Repository Structure

A suggested GitHub repository structure is:

```text
Budget-Allocation-Optimization/
│
├── README.md
│
├── Dataset/
│   ├── budget_allocations.csv
│   ├── department_performance.csv
│   ├── departments.csv
│   ├── expense_transactions.csv
│   ├── projects.csv
│   ├── spending_forecasts.csv
│   └── vendors.csv
│
├── Python/
│   ├── python_cleaning.py
│   ├── data_cleaning_eda.ipynb
│   └── EDA_Visualizations/
│
├── Cleaned_Datasets/
│   ├── budget_allocations_cleaned.csv
│   ├── department_performance_cleaned.csv
│   ├── departments_cleaned.csv
│   ├── expense_transactions_cleaned.csv
│   ├── projects_cleaned.csv
│   ├── spending_forecasts_cleaned.csv
│   └── vendors_cleaned.csv
│
├── SQL/
│   ├── database_creation.sql
│   ├── data_cleaning.sql
│   └── business_analysis_queries.sql
│
├── PowerBI/
│   ├── Budget_Analytics_Dashboard.pbix
│   └── Dashboard_Screenshots/
│
└── Documentation/
    ├── Project_Documentation.pdf
    ├── Python_Cleaning_Documentation.md
    ├── python_cleaning_summary.csv
    └── python_data_quality_audit.csv
```

*Adjust the folder and file names to match the actual files uploaded to GitHub.*

## 13. Conclusion

The Budget Allocation Optimization & Performance Analytics project demonstrates how Python, SQL, and Power BI can be integrated to transform raw financial data into meaningful business insights.

Python supports data cleaning, validation, and exploratory analysis. SQL supports structured data management and financial queries. Power BI provides interactive dashboards to monitor budgets, expenses, forecasts, vendors, projects, and departmental performance.

The overall goal is to support better financial planning, improve budget control, reduce unnecessary expenditure, and enable data-driven management decisions.

## 14. Skills Demonstrated

- Data Cleaning and Data Preprocessing
- Exploratory Data Analysis (EDA)
- Python Programming
- Pandas and NumPy
- Data Visualization
- SQL and MySQL
- Joins and Aggregations
- Power BI Dashboard Development
- DAX Measures
- Business Intelligence
- Financial Data Analysis
- Data Storytelling

---

**Project Category:** Data Analytics  
**Project Status:** Python analysis and Power BI dashboard development completed; SQL implementation and final validation evidence to be documented as completed when verified.
