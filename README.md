# Diabetes Hospital Readmission Analysis

## Student Information

- **Name:** Jessica Gracia
- **Student ID:** 2802435304
- **Class:** LA18
- **Course:** Enterprise Analytics
- **University:** BINUS University

## Project Overview

This project applies descriptive, predictive, and prescriptive analytics to historical hospital encounters involving patients with diabetes. The objective is to evaluate how analytics-assisted prioritization can support limited post-discharge follow-up resource allocation.

## Dataset

- **Dataset:** Diabetes 130-US Hospitals for Years 1999–2008
- **Source:** UCI Machine Learning Repository
- **Dataset URL:** https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008
- **DOI:** https://doi.org/10.24432/C5230J
- **License:** CC BY 4.0
- **Original encounters:** 101,766
- **Analytical cohort:** 99,343

## Business Questions

1. **Descriptive:** Which encounter characteristics are associated with higher 30-day readmission rates?
2. **Predictive:** How effectively can Logistic Regression and Random Forest predict early hospital readmission?
3. **Prescriptive:** How can limited follow-up capacity be allocated using predicted readmission risk compared with alternative prioritization strategies?

## Key Findings

- The observed early readmission rate is 11.39%.
- Random Forest achieves a ROC-AUC of 0.6802 and a PR-AUC of 0.2250.
- At 30% follow-up capacity, Random Forest captures 52.51% of historical early readmission events.
- Risk-based prioritization captures 112 additional events compared with the previous inpatient visits-based strategy at the same capacity.

## Dashboard

- **Live Dashboard:** [(https://projectdiabetesreadmission-dashboar.vercel.app/)](https://projectdiabetesreadmission-dashboar.vercel.app/)
- **Local Dashboard:** dashboard/index.html

The interactive dashboard provides descriptive filters, predictive model comparisons, and follow-up capacity simulations.

## Project Structure

- `dashboard/` — Interactive dashboard and screenshots.
- `data/raw/` — Original datasets.
- `data/processed/` — Processed analytical results.
- `notebook/` — Python analytical notebook.
- `outputs/` — Additional visualization outputs.
- `pipeline/` — Data pipeline architecture.
- `report/` — Final project report.
- `requirements.txt` — Python dependencies.

## How to Run

1. Clone or download this repository.
2. Open a terminal in the project root directory.
3. Install the required dependencies using `pip install -r requirements.txt`.
4. Install Jupyter Notebook using `pip install notebook` if necessary.
5. Launch Jupyter Notebook using `jupyter notebook`.
6. Open `notebook/2802435304_analysis.ipynb`.
7. Restart the kernel and run all cells.
8. Open `dashboard/dashboard.html` in a web browser to explore the dashboard.

The dashboard uses static analytical results and does not automatically refresh after notebook execution.

## Limitations

This project uses historical observational data. Predictive results require further validation, and prescriptive scenarios represent historical readmission coverage rather than prevented readmissions.

## AI Usage Disclosure

OpenAI ChatGPT was used to assist with coding, debugging, analytical explanations, dashboard development, and report preparation. AI-assisted outputs were reviewed and adapted by the student. Further details are provided in the report appendix.
