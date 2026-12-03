# Predicting 30-Day Hospital Readmission for Diabetic Patients

Which diabetic patients will return to the hospital within 30 days of discharge, and can a model help a care team decide whom to follow up with first?

This is our final project for **OPIM 5604 – Predictive Modeling** at the University of Connecticut (Fall 2026). We cleaned 101,766 hospital stays from 130 U.S. hospitals down to 69,987 unique patients, compared several classification models with cross-validation, and evaluated the final models once on a held-out test set.

## Key findings

| | |
|---|---|
| **Best model** | Tuned random forest, test AUC **0.656** (95% CI 0.641–0.673), matching its cross-validated AUC of 0.655 |
| **Interpretable alternative** | Tuned logistic regression, test AUC 0.650, inside the forest's confidence interval |
| **Strongest risk factors** | Discharge destination and prior-year inpatient visits |
| **HbA1c testing** | Associated with about 10% lower odds of readmission (OR 0.905, p = 0.014) |
| **Practical value** | Following up with the riskiest 20% of patients catches 39% of readmissions, about twice random selection |

![Readmission rates by prior visits, length of stay, medications and discharge destination](figures/eda_readmission_rates.png)

## Research questions

1. Which factors best predict 30-day readmission: prior visits, length of stay, medications or discharge destination?
2. Is testing HbA1c or changing diabetes medication linked to fewer readmissions?
3. How many readmissions can a model catch before discharge, and at what cost in false alarms?
4. How do 30-day readmission rates vary across patient age groups and admission types?

## Approach

- **Cleaning:** removed stays ending in death or hospice (these patients cannot be readmitted), then kept each patient's first stay so rows are independent and no patient appears in both training and test sets.
- **Missing values:** dropped `weight` (97% missing); other gaps were kept as a separate "Missing" category instead of being imputed.
- **Features:** ICD-9 diagnosis codes grouped into nine clinical categories, age converted to numeric midpoints, total prior visits, and medication counts.
- **Split:** 80/20 stratified train/test split (55,989 / 13,998 patients). All preprocessing runs inside a scikit-learn `Pipeline`, so it is re-fit in every cross-validation fold.
- **Models:** baseline ("always no"), logistic regression (plain and tuned), pruned decision tree, and tuned random forest. Tuning used cross-validated grid and randomized search, including whether to use class weights.
- **Evaluation:** ROC-AUC and PR-AUC (accuracy is misleading with a 9% positive rate), F1-optimal and cost-based cut-offs chosen on training data, grouped permutation importance, adjusted odds ratios from `statsmodels`, and probability calibration.

## Results (test set)

| Model | AUC | PR-AUC | Recall | Precision |
|---|---|---|---|---|
| Random forest (tuned) | 0.656 | 0.180 | 46.9% | 15.5% |
| Logistic regression (tuned) | 0.650 | 0.167 | 35.5% | 17.1% |
| Decision tree (pruned) | 0.638 | 0.157 | 43.5% | 15.3% |
| Baseline: always "no" | 0.500 | 0.090 | 0% | 0% |

Recall and precision use each model's F1-optimal cut-off, chosen on training data.

## Repository structure

```
├── diabetes_readmission.ipynb   # full analysis: cleaning, EDA, modeling, evaluation
├── data/
│   └── diabetic_data.csv        # UCI Diabetes 130-US Hospitals dataset
├── figures/                     # key charts used in the report
├── reports/
│   ├── Project_Report.docx      # written report (~10 pages)
│   └── Presentation.pptx        # final presentation slides
├── requirements.txt
└── README.md
```

## How to run

```bash
git clone https://github.com/<your-username>/diabetes-readmission-prediction.git
cd diabetes-readmission-prediction
pip install -r requirements.txt
jupyter notebook diabetes_readmission.ipynb
```

Run the notebook from the repository root so the relative path `data/diabetic_data.csv` resolves. The random forest search takes several minutes.

## Data

Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014). *Diabetes 130-US Hospitals for Years 1999–2008* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5230J. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); the file in `data/` is unchanged from the original.

Related paper: Strack et al. (2014). Impact of HbA1c measurement on hospital readmission rates: Analysis of 70,000 clinical database patient records. *BioMed Research International*, Article 781670.

## Team

To Huang · Tribhuwan Bhatta · Shrika Shandilya · Timothy Gilmore
