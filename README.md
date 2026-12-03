# data-science-tool-mastery

Data Science Tool Mastery Project: Telco Customer Churn
Overview

End-to-end data science project that analyses why telecom customers leave (churn) and predicts who is at risk. It covers data cleaning, exploratory analysis, statistical testing, machine learning, SQL and a Power BI dashboard.


Dataset


Telco Customer Churn (Kaggle, IBM sample data): 7,043 customers, 21 columns. Target: Churn.


Tools


Python, NumPy, Pandas, Matplotlib, Seaborn, SciPy, Scikit-learn, SQLite/SQL, Power BI, Jupyter Notebook, Git/GitHub


Project Structure

data/ : raw (telco.csv) and cleaned (telco_clean.csv) data

notebooks/ : 01_cleaning_eda, 02_statistics, 03_ml, 04_sql

sql/queries.sql : the six SQL queries

powerbi/churn_dashboard.pbix : two-page Power BI dashboard

images/ : all charts used in the report

report/Final_Report.docx : full written report


Key Findings

Overall churn rate is 26.5% (95% CI 25.5% to 27.6%).

Month-to-month contracts churn at 42.7% versus 2.8% for two-year contracts.

Fiber optic (41.9%) and electronic-check (45.3%) customers show the highest churn.

Month-to-month + fiber optic customers churn at 54.6%.

Churned customers have significantly shorter tenure (Welch t-test and Mann-Whitney p < 0.001, Cohen's d = -0.89). Gender is not related to churn (p = 0.487).

Tuned Random Forest: test ROC-AUC about 0.84, recall about 0.79 for churners. Logistic Regression performs similarly (CV AUC 0.845).


How to Run
Install Anaconda, or run pip install -r requirements.txt.
Download the dataset from Kaggle and save it as data/telco.csv.
Run jupyter notebook and execute notebooks 01 to 04 in order.


Limitations

Single-company snapshot, class imbalance (26.5% churn), correlation is not causation, missing variables (service quality, competitor offers) and sensitive attributes that need a fairness review before deployment.
