# Bank Analytics Project

## Project Overview

The **Bank Analytics Project** analyzes banking transactions and loan data to understand customer activity, credit and debit transactions, loan disbursement, repayment performance, and risk indicators.

The project contains two analysis areas:

1. **Credit & Debit Transaction Analytics** – explores transaction amounts, transaction types, branches, banks, transaction methods, monthly trends, and high-value transaction flags.
2. **Loan Analytics** – explores loan funding, collections, interest, branch and state performance, loan purpose, customer age groups, loan status, defaults, and delinquency.

## Project Objectives

- Analyze credit and debit transaction activity.
- Compare total credit and debit amounts.
- Understand monthly transaction trends.
- Compare transaction amounts across branches and banks.
- Examine transaction methods and identify high-value transactions.
- Analyze loan amounts, funded amounts, collections, and interest.
- Review loan distribution by state, branch, grade, age group, and purpose.
- Monitor default and delinquency indicators.
- Present key findings through dashboards and a project presentation.

## Tools & Technologies

- **Microsoft Excel** – data preparation, analysis, PivotTables, and dashboards.
- **Power Query** – data transformation and cleaning.
- **Microsoft Power BI** – interactive dashboards.
- **Tableau** – data visualization and dashboards.
- **MySQL** – database management and SQL queries.

## Project Structure

```text
Bank_Analytics/
│
├── Bank Data Analytics.csv
├── Bank Data Analytics.xlsx
├── Column Details (1).xlsx
├── Debit and Credit banking_data (1).xlsx
├── Banking_Analytics_Presentation_Group_3 (2).pptx
│
├── Credit_Debit_ dashboard/
│   ├── Credit-Debit_Dashboard.xlsx
│   ├── Credit Debit Power BI.pbix
│   ├── Bank Credit & Debit Analytics Dashboard-2.twbx
│   └── credit_debit.sql
│
└── Loan_dashboards/
    ├── Banking_Analytics_Project Loan Final.xlsx
    ├── Bank Analytics Dashboard.twbx
    ├── Bank analytics Power BI.pbix
    └── Banking analytics.sql
```

## 1. Credit & Debit Transaction Analytics

This section analyzes banking transaction data containing customer ID, customer name, account number, transaction date, transaction type, amount, balance, branch, transaction method, currency, and bank name.

### Analysis Included

- Total Credit Amount
- Total Debit Amount
- Credit-to-Debit Ratio
- Net Transaction Amount
- Account Activity Ratio
- Monthly Transaction Count and Amount
- Transaction Amount by Branch
- Transaction Amount by Bank
- Transaction Method Distribution
- Month-over-Month Branch Transaction Growth
- High-Risk Transaction Flag based on the SQL condition `amount > 4500`
- Monthly Count of Transactions Above the Same Amount Threshold

### SQL Analysis

The `credit_debit.sql` file creates the `banking` database and `credit_debit` table, loads transaction data, and contains SQL queries for transaction analysis.

**Note:** Update the local CSV file path in the `LOAD DATA INFILE` statement before executing the SQL script in MySQL.

## 2. Loan Analytics

This section analyzes loan-related information, including customer and account details, loan status, loan amount, funded amount, repayment amounts, interest, fees, default status, and delinquency status.

### Analysis Included

- Total Loan Amount Funded
- Total Number of Loans
- Total Collections
- Total Interest Received
- Branch-wise Revenue from Interest and Fees
- State-wise Loan Amount
- Loan Amount by Purpose Category
- Loan Disbursement Trend
- Grade-wise Loan Amount
- Default Loan Count and Rate
- Delinquent Loan Count and Rate
- Loan Status-wise Amount
- Age-group-wise Loan Amount
- Verification Status
- Loan Maturity Distribution

### SQL Analysis

The `Banking analytics.sql` file creates and loads the `banking_analytics` table and contains SQL queries for loan analysis.

**Note:** Update the local CSV file path in the SQL import statement before executing the script.

## How to Use the Project

1. Download or clone this project folder.
2. Open the Excel workbooks to review the source data, analysis sheets, and dashboards.
3. Open the `.pbix` files using Microsoft Power BI Desktop.
4. Open the `.twbx` files using Tableau Desktop or Tableau Reader.
5. Open the relevant `.sql` file in MySQL Workbench.
6. Create or select the required database.
7. Update the CSV import path and execute the SQL script.
8. Review the dashboards and presentation to understand the analysis and findings.

## Key Files

| File | Purpose |
|---|---|
| `Credit-Debit_Dashboard.xlsx` | Credit and Debit Analysis Workbook |
| `Credit Debit Power BI.pbix` | Credit and Debit Power BI Dashboard |
| `Bank Credit & Debit Analytics Dashboard-2.twbx` | Credit and Debit Tableau Dashboard |
| `credit_debit.sql` | SQL Queries for Transaction Analysis |
| `Banking_Analytics_Project Loan Final.xlsx` | Loan Analysis Workbook |
| `Bank analytics Power BI.pbix` | Loan Power BI Dashboard |
| `Bank Analytics Dashboard.twbx` | Loan Tableau Dashboard |
| `Banking analytics.sql` | SQL Queries for Loan Analysis |
| `Banking_Analytics_Presentation_Group_3 (2).pptx` | Project Presentation |

## Conclusion

This project brings together transaction analytics and loan analytics to provide a clearer view of banking operations.

Excel, Power BI, Tableau, and SQL are used to organize, analyze, and present banking data in a structured way.

The dashboards help users explore transaction activity, loan distribution, collections, and risk-related indicators.

---

## Author

**Arti Wakde**

Aspiring Data Analyst | B.Tech Computer Science

**Skills:** Excel | SQL | Power BI | Tableau | Python

**GitHub:** https://github.com/wakdearti

**LinkedIn:** https://linkedin.com/in/arti-wakde-13a557304



*Prepared as a Data Analytics Portfolio Project.*
