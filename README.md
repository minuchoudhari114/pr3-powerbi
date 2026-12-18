::: {align="center"}
# 🏦 HDFC BANK -- BANKING ANALYTICS DASHBOARD

### Power BI \| Data Analytics \| Interactive Dashboard

**Powering Insights Through Data**
:::

------------------------------------------------------------------------

## 📌 Project Overview

The **HDFC Bank Banking Analytics Dashboard** is a Power BI project
designed to explore banking data through interactive reports and visual
summaries.

The report is organized into three analytical pages:

1.  **Deposit vs Targets** -- deposit performance and target
    achievement.
2.  **Loan Portfolio** -- EMI collections, repayment activity and
    outstanding balances.
3.  **Branch Performance** -- transaction activity and performance
    across branches and regions.

The dashboard uses a consistent dark navy theme with blue and red
highlights.

## 🎯 Project Objectives

-   Analyze deposit performance against targets.
-   Review EMI collections and repayment activity.
-   Compare loan-related measures across products.
-   Explore transaction value and volume by branch and region.
-   Present key information through KPI cards, charts, a map and a
    matrix.

## 🛠️ Tools & Technologies

-   **Microsoft Power BI Desktop** -- data modelling and dashboard
    development
-   **Power Query** -- data import and preparation
-   **DAX** -- measures and calculations
-   **CSV files** -- source dataset

## 📂 Dataset

The project dataset contains these source tables:

  Table                    Description
  ------------------------ ---------------------------------------
  `DimDate`                Date, year, quarter and month details
  `DimBranch`              Branch, city, zone and region details
  `DimAccount`             Account and customer details
  `DimProduct`             Product details
  `FactTransactions`       Transaction type, date and amount
  `FactLoanRepayments`     EMI amount and outstanding balance
  `BranchDepositTargets`   Branch-wise deposit targets

## 📊 Dashboard Pages

### 1. Deposit vs Targets

This page focuses on deposit performance and target achievement.

**Key elements:** - Total Deposits - Deposit Target - Achievement % -
YoY Deposit Growth - Monthly Deposit Trend - Region-wise comparison of
deposits and targets - Interactive year, quarter and zone filters

**Screenshot:**

![Deposit vs Targets Dashboard](images/page-1-deposit-vs-targets.png)

### 2. Loan Portfolio

This page provides an overview of loan repayment activity and
outstanding balances.

**Key elements:** - Total EMI - Total Repayments - Loan Accounts -
Average Outstanding Balance - Outstanding Balance by Loan Product -
Monthly EMI Collection Trend - EMI Collection by Loan Product -
City-wise map - Loan Portfolio Summary matrix

**Screenshot:**

![Loan Portfolio Dashboard](images/page-2-loan-portfolio.png)

### 3. Branch Performance

This page explores transaction activity across branches and regions.

**Key elements:** - Total Branches - Total Transactions - Total
Transaction Value - Average Transaction Value - Branch-wise Transaction
Value - Region-wise Transaction Volume - City-wise Branch Performance
map - Branch Performance Summary matrix - Year, zone and region filters

**Screenshot:**

![Branch Performance Dashboard](images/page-3-branch-performance.png)

## ✨ Key Features

-   Interactive slicers and filters
-   KPI cards for quick performance tracking
-   Branch and regional comparisons
-   Monthly trend analysis
-   Map-based geographic view
-   Matrix summaries
-   Consistent dashboard theme and layout

## ▶️ Project Demo

Add your project demonstration video link here:

**[Watch the Banking Analytics Dashboard Demo](YOUR_VIDEO_LINK_HERE)**

## 📁 Suggested Repository Structure

``` text
HDFC-Bank-Banking-Analytics/
│
├── Dataset/
│   ├── DimDate.csv
│   ├── DimBranch.csv
│   ├── DimAccount.csv
│   ├── DimProduct.csv
│   ├── FactTransactions.csv
│   ├── FactLoanRepayments.csv
│   └── BranchDepositTargets.csv
│
├── Images/
│   ├── page-1-deposit-vs-targets.png
│   ├── page-2-loan-portfolio.png
│   └── page-3-branch-performance.png
│
├── HDFC-Banking-Analytics.pbix
└── README.md
```

*Update the folder and file names above to match the files you actually
upload.*

## 👩‍💻 Developed By

**Minakshi Choudhari**\
BCA -- 2nd Year\
**S.S. Agrawal College**

------------------------------------------------------------------------

::: {align="center"}
**HDFC BANK -- BANKING ANALYTICS DASHBOARD**

*Powering Insights Through Data*
:::
