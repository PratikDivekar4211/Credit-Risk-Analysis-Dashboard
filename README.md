# 🏦 Credit Risk Analysis Dashboard (Excel · Python · Power BI)

An end-to-end credit risk analytics project that takes a raw loan dataset through **data auditing (Excel)**, **cleaning and EDA (Python)**, and an **interactive Power BI dashboard** to identify which borrower and loan characteristics drive loan defaults.

![Credit Risk Dashboard](images/Dashboard_image.png)

---

## 🎯 Business Objective

Lenders lose money when borrowers default. This project helps answer:

- What is the overall **default rate** of the loan portfolio?
- Which **loan grades, loan purposes, and home-ownership groups** carry the highest risk?
- Does a borrower's **previous default history** predict future default?
- How do **loan amounts** differ between defaulters and non-defaulters across income groups?

---

## 🔄 Project Workflow

```
Raw Data (32,581 loans)
   → Excel: data audit, missing-value and duplicate checks
   → Python: EDA, cleaning, validation flags
   → Cleaned Data (32,416 loans)
   → Power BI: data model, DAX measures, interactive dashboard
```

---

## 📊 Dashboard Overview

**KPI cards:** Total Loans · Defaulted Loans · Default Rate · Average Loan Amount · Average Interest Rate · Average Borrower Income

**Visuals:**
- Loan Status Distribution (default vs non-default)
- Default Rate by Loan Grade
- Default Rate by Loan Intent
- Default Rate by Home Ownership
- Default Rate by Previous Credit History (prior default on file)
- Average Loan Amount by Borrower Income Group (split by loan status)

**Slicers:** Loan Grade · Loan Intent · Home Ownership · Prior Default on File

---

## 📈 Key Results

| KPI | Value |
|---|---|
| Total Loans | 32.4K |
| Defaulted Loans | 7.1K |
| Default Rate | 21.9% |
| Average Loan Amount | ₹9.6K |
| Average Interest Rate | 11.02% |
| Average Borrower Income | ₹66K |

---

## 💡 Key Insights

- **Loan grade is the strongest risk signal.** Default rate rises sharply from **9.96% (Grade A)** to **16.32% (B)**, **20.75% (C)**, **59.06% (D)**, and **64.49% (E)**. A large jump appears at Grade D.
- **Previous default history matters.** Borrowers with a prior default on file default at **37.87%**, compared with **18.43%** for those without, roughly double.
- **Renters carry the highest risk.** Default rate is **31.61% for renters** and **31.13% for "Other"**, versus **12.62% for mortgage holders** and **7.49% for homeowners**.
- **Loan purpose matters.** Debt consolidation (**28.68%**), medical (**26.76%**), and home improvement (**26.15%**) loans default more often than personal (**19.90%**) and education (**17.25%**) loans.
- **Defaulters borrow more.** In every income group, defaulted loans have a higher average loan amount than non-defaulted loans, which points to over-borrowing relative to income.
- **Portfolio split:** about 78% of loans are performing and about 22% have defaulted.

---

## 🗂️ Dataset

**Raw file:** `credit_risk_dataset.csv` (32,581 rows × 12 columns)

| Column | Description |
|---|---|
| person_age | Borrower age |
| person_income | Annual income |
| person_home_ownership | RENT / OWN / MORTGAGE / OTHER |
| person_emp_length | Employment length (years) |
| loan_intent | Purpose of the loan |
| loan_grade | Loan grade (A-G) |
| loan_amnt | Loan amount |
| loan_int_rate | Interest rate (%) |
| loan_status | 0 = Non-default, 1 = Default |
| loan_percent_income | Loan amount as a share of income |
| cb_person_default_on_file | Prior default on file (Y/N) |
| cb_person_cred_hist_length | Credit history length (years) |

---

## 🧹 Data Cleaning & Preparation

Performed in Excel (audit) and Python (cleaning):

- **Missing values:** `person_emp_length` (895) and `loan_int_rate` (3,116) were imputed with the **median**; `emp_length_missing_flag` and `int_rate_missing_flag` columns preserve which rows were imputed
- **Duplicates:** 165 duplicate records removed (**32,581 → 32,416 rows**)
- **Outlier detection:** IQR method applied to age, income, employment length, loan amount, and interest rate
- **Validation flags:** added `age_review_flag`, `income_validation`, and `loan_amount_validation` columns to mark records that need review (for example, unrealistic ages or employment lengths) instead of silently deleting them
- **Derived field:** borrower income groups (Up to 25K to Above 150K) for the dashboard

---

## 🧮 Example DAX Measures

```DAX
Total Loans      = COUNTROWS(credit_risk)
Defaulted Loans  = CALCULATE(COUNTROWS(credit_risk), credit_risk[loan_status] = 1)
Default Rate     = DIVIDE([Defaulted Loans], [Total Loans])
Avg Loan Amount  = AVERAGE(credit_risk[loan_amnt])
Avg Interest Rate = AVERAGE(credit_risk[loan_int_rate])
Avg Borrower Income = AVERAGE(credit_risk[person_income])
```

> Update the table and column names to match your model.

---

## 🛠️ Tech Stack

- **Excel**: data audit, missing-value and duplicate checks
- **Python** (pandas, NumPy, Matplotlib, Seaborn): EDA and cleaning in Jupyter
- **Power BI + DAX**: data modeling, measures, interactive dashboard

---

## 📁 Repository Structure

```
├── data/
│   ├── credit_risk_dataset.csv        # raw data
│   ├── Credit_Risk_Cleaned.csv        # cleaned data used in Power BI
│   └── credit_risk_analysis.xlsx      # audit workbook
├── notebooks/
│   └── Credit_Risk_Analysis_EDA.ipynb
├── dashboard/
│   └── credit_risk_analysis_project.pbix
├── images/
│   └── Dashboard_image.png
└── README.md
```

---

## ▶️ How to Use

1. Clone or download this repository.
2. Open `notebooks/Credit_Risk_Analysis_EDA.ipynb` to see the EDA and cleaning steps (`pip install pandas numpy matplotlib seaborn openpyxl`).
3. Open `dashboard/credit_risk_analysis_project.pbix` in **Power BI Desktop**.
4. If prompted, point the data source to `data/Credit_Risk_Cleaned.csv`.
5. Use the slicers to explore risk by grade, intent, home ownership, and prior default.

---

## 🚀 Future Improvements

- Build a **predictive model** (logistic regression / random forest) to score default probability
- Add **expected loss** metrics (probability of default × exposure)
- Add age and credit-history-length segmentation
- Publish to Power BI Service with scheduled refresh

---

## 👤 Author

**Pratik Divekar**
📍 Pune, India
🔗 [LinkedIn](https://www.linkedin.com/in/pratik-divekar-a3466637b) | 💻 [GitHub](https://github.com/PratikDivekar4211)

⭐ If you found this project useful, consider giving it a star!
