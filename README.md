# About the Project
This is a group project for the subject **Statistics and Data Analysis** at **Rennes School of Business**. It analyses credit risk using the **Give Me Some Credit** dataset, which describes about 150,000 borrowers by age, income, debt, credit use, and history of late payments.
 
By combining data cleaning, descriptive statistics, hypothesis testing, and predictive modelling, we answer the research question: **"Can we predict which borrowers will have serious late payments in the next two years, and which borrower profiles are the most risky?"**
 
The insights from this analysis show how a bank could use data to **reduce credit losses** and **make faster, better-informed lending decisions**. The work was shared among a team of five students, each responsible for one part of the analysis.
 
## Team members
*   **Yisha Han**: Introduction & Dataset
*   **Ghita Benjelloun Zahr**: Data Cleaning & Preprocessing
*   **Nino Baindurashvili**: Descriptive Statistics
*   **Leyao Huang**: EDA & Statistical Analysis
*   **[Alan Guimont](https://github.com/alanguimont-lab)**: Risk Scoring & Conclusion

## The Dataset
The dataset comes from the **[Kaggle](https://www.kaggle.com/)** competition **[Give Me Some Credit](https://www.kaggle.com/competitions/GiveMeSomeCredit/data)**.
*   **cs-training.csv:** 150,000 borrowers, 10 borrower variables, and 1 target variable. After cleaning, **149,730 borrowers** remain.
*   **Target:** `SeriousDlqin2yrs` = 1 if the borrower was 90 days or more late in the next two years (**6.6%** of borrowers), 0 otherwise.
*   **Data Dictionary.xls:** definition of each variable.
We do not use cs-test.csv because its target answers are not available to evaluate the models.
 
## Folders and organization
```
M1_Risk_Scoring/
│
├── data/
│   ├── raw/
│   │   ├── cs-training.csv
│   │   └── Data Dictionary.xls
│   └── cleaned/
│       └── credit_clean.csv
│
├── notebooks/
│   └── Risk_Scoring.ipynb
│
└── README.md
```
 
## Methodology
**1. Introduction & Dataset:** Present the business question, the variables, and the share of risky borrowers.
**2. Data Cleaning & Preprocessing:** Check duplicates, fill missing values (monthly income and number of dependents) with the median, and remove impossible values (age 0, error codes 96 and 98 in the late-payment columns).
**3. Descriptive Statistics:** Summarise the borrowers with summary statistics, histograms, and boxplots, and test the normal distribution of key variables.
**4. EDA & Statistical Analysis:** Compare borrowers with and without serious delinquency using t-tests and Mann-Whitney tests.
**5. Risk Scoring & Conclusion:** Compare Logistic Regression and Random Forest, identify the most important variables and the riskiest borrower profiles, and give recommendations to the bank.
 
## Key Findings
*   Only **6.6%** of borrowers had serious delinquency, so accuracy alone is misleading: predicting "no risk" for everyone already gives 93.4%.
*   We chose the **Random Forest**, which catches more risky borrowers than Logistic Regression (recall 0.166 vs 0.145).
*   Borrowers already **90+ days late at least once** have a **41.2%** risk, and those using **100% or more of their credit limit** have **37.2%**, compared with a 6.6% average.
*   The model works best as a **first filter** for the bank, combined with simple rules based on past late payments and credit use.

## Tools and Technologies
- Python (Pandas, NumPy, Matplotlib, Seaborn, SciPy, scikit-learn)
- Google Colab / Jupyter Notebook
- GitHub repository
