# Customer Churn & Retention Analysis

## Overview

This portfolio project analyses a 10,021-customer relational SQLite dataset using SQL and Python. It builds a reproducible customer-level analytical table from customer, subscription, and support data; validates data quality; quantifies churn and revenue impact; identifies high-risk segments; and translates findings into retention recommendations.

> **Disclosure:** The original small dataset was synthetically expanded to 10,021 customers for analytical practice. Results should not be interpreted as real company performance.

## Tools

- SQL and SQLite
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook

## Project files

- `customer_churn_analysis_portfolio.ipynb` — fully executed analysis
- `customer_churn_new.db` — SQLite source database
- `customer_churn_analysis_clean.csv` — customer-level analytical output
- `requirements.txt` — required Python packages

## Business questions

1. What is the overall churn and retention performance?
2. Which plans and contract types have the highest churn?
3. How are support contact and escalation history associated with churn?
4. What is the recurring-revenue impact of churn?
5. Which customer segments should retention teams prioritise?

## Key findings

- Overall churn rate: **29.50%**
- Monthly-contract churn: **51.77%**, versus **9.65%** for annual contracts
- Basic-plan churn: **46.91%**, versus **11.91%** for Premium
- Customers with support contact churn at **53.10%**, versus **17.69%** without support contact
- Customers with an escalation churn at **68.30%**, versus **20.03%** without escalation
- Monthly recurring revenue lost: **39,195.44** in unspecified monetary units
- Competitor switching is the largest cancellation reason

## Recommendations

- Convert high-risk monthly customers to annual contracts through controlled offers.
- Trigger retention outreach after repeated complaints or the first escalation.
- Investigate competitor switching through structured exit surveys.
- Review Basic-plan value, pricing, content, and streaming quality.
- Validate interventions through treatment-and-control experiments.

## How to run

1. Keep the notebook and `customer_churn_new.db` in the same folder.
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `customer_churn_analysis_portfolio.ipynb` and run all cells from top to bottom.

## Resume-ready project bullets

- Built an end-to-end customer churn analysis on a **10K+ synthetically expanded relational dataset**, using SQL, SQLite, Pandas, Matplotlib, and Seaborn to integrate three tables, validate data quality, and create a reproducible customer-level analytical model.
- Identified monthly contracts (**51.8% churn**), support-contact customers (**53.1%**), and escalated cases (**68.3%**) as high-risk segments; quantified recurring-revenue loss and translated findings into targeted retention recommendations.

## Important limitation

The supplied churn score is strongly derived from the churn outcome and creates target leakage. It is documented but excluded from the driver analysis and should not be presented as a predictive model built in this project.
