# Customer Churn Analysis — Data Cleaning Project

##  Problem Statement

A subscription-based business is experiencing a churn rate of **15–20% monthly**, significantly above the industry benchmark of 5–7%. Leadership has no clear visibility into *why* customers are leaving, *which* segments are most at risk, or *when* in the customer lifecycle churn is most likely to happen.

This project works through the first — and most critical — stage of solving that problem: **turning messy, unreliable raw data into a clean, trustworthy dataset ready for analysis.**

##  Objectives

1. Identify and document data quality issues in the raw dataset
2. Clean and standardize the data using a reproducible, step-by-step process
3. Produce an analysis-ready dataset for churn-driver identification and customer segmentation
4. Build the foundation for actionable retention recommendations

##  Project Structure

```
├── customer_churn_dirty.csv    # Raw, uncleaned dataset (1,250 rows)
├── salesd.ipynb                # Jupyter notebook — cleaning workflow
└── README.md                   # This file
```

##  Dataset

**File:** `customer_churn_dirty.csv`
**Rows:** 1,250 | **Columns:** 17

| Column | Description |
|---|---|
| CustomerID | Unique customer identifier |
| gender | Customer gender |
| SeniorCitizen | Whether customer is a senior citizen |
| Partner | Whether customer has a partner |
| Dependents | Whether customer has dependents |
| City | Customer's city |
| SignupDate | Date customer signed up |
| tenure_months | Number of months as a customer |
| Contract | Contract type (month-to-month, one year, two year) |
| PaymentMethod | How the customer pays |
| InternetService | Type of internet service |
| TechSupport | Whether customer has tech support |
| PaperlessBilling | Whether billing is paperless |
| NumSupportTickets | Number of support tickets raised |
| MonthlyCharges | Monthly billed amount |
| TotalCharges | Total amount billed to date |
| Churn | Whether the customer has churned (target variable) |

##  Data Quality Issues Identified

The raw dataset intentionally mirrors the kind of mess found in real production data:

- **Inconsistent categorical labels** — e.g. `Male` / `male` / `M` / `FEMALE` all representing the same value
- **Mixed data types within a single column** — `Churn` contains `Yes/No`, `1/0`, and `TRUE/FALSE` simultaneously
- **Multiple date formats** in `SignupDate` (`YYYY-MM-DD`, `DD/MM/YYYY`, `MM-DD-YYYY`, `DD-Mon-YYYY`)
- **Currency-formatted numbers** — some `MonthlyCharges` values stored as strings (e.g. `"$54.02"`)
- **Invalid placeholder text** — `TotalCharges` contains blank strings and `"N/A"` instead of proper nulls
- **Impossible values** — negative entries in `NumSupportTickets`
- **Outliers** — support ticket counts as high as `999`
- **Duplicate records** — exact duplicate rows, plus near-duplicates caused by whitespace/casing differences in `CustomerID`
- **Missing values** scattered across every column, including fully blank rows

##  Cleaning Process

The cleaning workflow follows an incremental, verifiable order — each step is checked against `df.shape` and `df.isnull().sum()` before moving to the next, to catch errors early rather than after they compound:

1. **Baseline check** — load raw data, record starting shape and null counts
2. **Identity column (`CustomerID`)** — strip whitespace, drop rows with missing IDs, remove duplicates
3. **Numeric columns (`MonthlyCharges`, `TotalCharges`)** — strip currency symbols and placeholder text, convert to numeric, impute missing values with the median
4. **Categorical columns** — standardize casing/whitespace, impute missing values with the mode or an explicit `"Unknown"` category
5. **Date column (`SignupDate`)** — parse multiple date formats into a single consistent format
6. **Target variable (`Churn`)** — standardize to a single boolean representation; drop rows where it's missing rather than impute
7. **Final validation** — confirm no unexpected nulls remain and row count is as expected

##  Tools Used

- **Python 3.11**
- **pandas** — data manipulation and cleaning
- **Jupyter Notebook** (via VS Code) — interactive analysis environment

##  How to Run

1. Clone or download this project folder
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   .venv\Scripts\Activate.ps1   # Windows PowerShell
   ```
3. Install dependencies:
   ```bash
   pip install pandas jupyter ipykernel
   ```
4. Open `salesd.ipynb` in VS Code (or Jupyter Lab) and select the `.venv` kernel
5. Run cells sequentially from the top
 Status

 In progress — data cleaning stage. Next steps: exploratory data analysis, churn-driver identification, customer risk segmentation, and retention recommendations.

##  Author

CRAIG

---
*This dataset is synthetic and was generated for portfolio/practice purposes, modeled on the structure of the public Telco Customer Churn dataset.*