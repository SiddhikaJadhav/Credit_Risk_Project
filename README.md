# Credit Risk Analysis

Consumer Lending Risk Insights Through Data-Driven Analytics

## Overview
This project analyzes consumer lending data to identify factors associated with payment difficulties and support responsible lending decisions using Python, exploratory data analysis (EDA), and statistical hypothesis testing.

## Objectives
- Understand applicant profiles and previous loan history.
- Identify potential credit risk indicators.
- Test five business hypotheses using statistical methods.
- Recommend practical and fair lending strategies.

## Dataset
| File | Description |
|---|---|
| `credit_risk_applicants.csv` | Current applicant information |
| `credit_risk_previous_loans.csv` | Historical loan applications |
| `credit_risk_metadata.csv` | Variable definitions |

The datasets are linked using `SK_ID_CURR`. `TARGET = 1` indicates dataset-defined payment difficulties; `TARGET = 0` indicates no recorded payment difficulties under that definition. See [dataset instructions](data/README.md).

## Project workflow
1. Import libraries and load datasets.
2. Understand and clean data (missing values, anomalies and outliers).
3. Perform feature engineering and integrate previous loan history.
4. Conduct univariate, bivariate and multivariate EDA and correlation analysis.
5. Perform statistical hypothesis testing.
6. Explore customer risk segmentation and business recommendations.

## Hypothesis testing
Significance level: 0.05. Reject H0 when p <= 0.05; otherwise fail to reject H0.

| Hypothesis | Test | Reported decision |
|---|---|---|
| Defaulters have lower mean income | One-sided Welch t-test | Fail to reject H0 |
| Default rates differ across genders | Two-proportion Z-test | Reject H0 |
| Education and default are associated | Chi-square test | Reject H0 |
| Previous rejections are associated with higher default rates | Two-proportion Z-test | Reject H0 |
| Default rate exceeds the benchmark | One-sample proportion Z-test | Fail to reject H0 |

The gender comparison uses female and male records. The 10% benchmark is hypothetical, not a verified industry rate. The notebook includes Holm-adjusted p-values; full execution and reconciliation with the report remain unverified.

## Key findings
- The reported payment difficulty rate is 8.07%.
- External credit scores are lower among applicants with payment difficulties.
- Previous loan rejections are associated with higher observed payment difficulty rates (10.32% versus 7.07% among applicants with recorded history).
- Income alone is insufficient to distinguish repayment risk under the specified test.

## Business recommendations
- Assess repayment affordability and verified financial information together.
- Review previous rejections and existing debts before approval.
- Verify income and employment when information is incomplete.
- Use demographic comparisons for fairness audits, not automatic rejection.
- Monitor payment difficulty rates against a reliable, comparable benchmark.

## Technologies
Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn, SciPy and Statsmodels.

## How to run
1. Download or clone this repository.
2. Open a terminal in the repository root.
3. Install dependencies:
   ```bash
   python -m pip install -r requirements.txt
   ```
4. Place the three CSV files in the repository root using the exact filenames listed above. The notebook uses relative paths; the `data/` folder contains documentation only.
5. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
6. Open `Consumer_Lending_Risk_Final.ipynb` and run all cells in order. Large datasets require sufficient memory.

## Deliverables
- [Jupyter Notebook](Consumer_Lending_Risk_Final.ipynb)
- [Analysis Report (Word)](Credit_Risk_Analysis_Report.docx)

## Limitations
Missing data, class imbalance, potential confounding and the absence of a verified benchmark limit interpretation. Observed associations do not establish causation. Risk segments are exploratory and not a validated lending model. Reported findings are retained from the project report, not newly recalculated for this README.
