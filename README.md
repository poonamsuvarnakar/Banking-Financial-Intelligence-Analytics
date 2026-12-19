# 🏦 Banking & Financial Intelligence Analytics

![Altivon Bank](images/altivon-logo.png)

**Customer intelligence | Lending portfolio analysis | Deposit analytics | Financial KPI reporting**

## 📌 Overview

This project is developed for **Altivon Bank**, a fictional financial institution created to simulate real-world banking operations. It analyses customer behaviour, lending portfolios, deposits and financial performance to support data-driven business decisions.

The project combines Python-based exploratory data analysis (EDA) with interactive Power BI dashboards to explore 3,000 banking records across 25 original attributes.

## 🎯 Business Problem

- Understand customer demographics, income segments and banking relationships.
- Identify lending and deposit concentration across customer segments.
- Explore relationships between financial balances and customer characteristics.
- Monitor key banking metrics and support informed portfolio management and lending-risk discussions.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python, Pandas, NumPy | Data exploration and preparation |
| Matplotlib, Seaborn | Statistical visualisation and correlation analysis |
| Jupyter Notebook | Reproducible exploratory analysis |
| Power BI, DAX | Relational modelling, calculated columns, measures and dashboards |

## 📂 Project Structure

```text
Banking-Financial-Intelligence-Analytics/
├── Dashboard/
│   └── Banking Dashboard (2025)(1).pbix
├── datasets/
│   └── Banking.csv
├── Notebook/
│   ├── BankEDA (Version 1)(1).ipynb
│   └── BankEDA (Version 2)(4).ipynb
├── Report/
│   ├── Banking Report - Banking & Financial Intelligence Analytics.pdf
│   └── Banking Report - ppt.pdf
├── images/
│   ├── loan-analysis.png
│   ├── deposit-analysis.png
└── README.md
```

## 📊 Dataset

The client dataset includes demographic information, estimated income, occupation, nationality, loyalty classification, risk weighting, account balances, bank loans and business lending. The documented Power BI model includes Client-Banking, Banking Relationship, Gender, Investment Advisor and Period tables connected through relational keys.

## 🔍 Data Preparation & EDA

- Inspected dataset dimensions, data types, missing values and descriptive statistics.
- Converted joining dates to datetime and grouped customers into low, middle and high income bands.
- Created engagement days, engagement timeframe and processing fee calculated columns in Power BI.
- Performed univariate and bivariate analysis using count plots, histograms and scatter plots.
- Used correlation heatmaps and fitted trend lines to explore relationships between numerical variables.

## 💡 Key Findings

- Middle-income customers form the largest income segment (1,517 of 3,000 records in the second notebook).
- Bank deposits and savings balances show a strong positive relationship, suggesting opportunities for coordinated account offerings.
- Age and estimated income show moderate relationships with selected financial balances.
- Business lending and bank loans exhibit a moderate relationship, while property ownership has weaker relationships with the selected financial variables.
- The presentation's selected report view shows the middle-income segment with the highest bank loan balance, and European customers with the highest loan balance by nationality. These are descriptive findings, not evidence of repayment risk.

## 📈 Power BI Dashboard

### 1. Home / Executive Overview
![Home dashboard](images/home-dashboard.png)

### 2. Loan Analysis
![Loan analysis](images/loan-analysis.png)

Explore total loans, bank loans, business lending and credit card balances by income band, nationality, occupation and banking relationship.

### 3. Deposit Analysis
![Deposit analysis](images/deposit-analysis.png)

Monitor total deposits, bank deposits, savings and checking balances across customer segments.

Consolidated view of financial and customer KPIs. Screenshots are extracted from the supplied project report and may reflect different filter selections or dashboard versions.

## 🧮 Key DAX Measures

```dax
Total Clients = DISTINCTCOUNT('Clients - Banking'[Client ID])
Total Loan = [Bank Loan] + [Business Lending] + [Credit Cards Balance]
Total Deposit = [Bank Deposit] + [Savings Account] + [Foreign Currency Account] + [Checking Accounts]
```

Other documented DAX functions include `SUM`, `SUMX`, `SWITCH` and `DATEDIFF`.

## 🚀 How to Run

1. Clone or download this repository.
2. Install the Python dependencies: `pip install pandas numpy matplotlib seaborn jupyter`.
3. Open the notebooks in Jupyter and update the CSV path to `../datasets/Banking.csv` when running from the Notebook folder.
4. Run the notebook cells in order.
5. Open the PBIX file in Power BI Desktop. Update source paths if required and refresh the data.
6. Explore dashboard pages using the available filters and navigation.

## 📋 Business Recommendations

- Explore targeted banking products for customers with substantial balances across multiple accounts.
- Monitor lending concentration by income segment and banking relationship.
- Evaluate personal and business lending exposure together where appropriate.
- Extend the analysis with verified repayment history, default outcomes and affordability metrics before developing any credit-risk prediction or loan approval model.

## ⚠️ Scope & Limitations

This is an educational portfolio case study, not a production banking or credit-scoring system. Correlations do not establish causation. Report screenshots and presentation figures may use different filters; they should not be interpreted as a single reconciled portfolio total. The raw CSV was not included in the files supplied for this README; verify dataset paths and publication permissions before uploading.

## 👤 Author

**Poonam Suvarnakar** | Data Analyst Portfolio

https://www.linkedin.com/in/poonam-suvarnakar-870a343b8/
