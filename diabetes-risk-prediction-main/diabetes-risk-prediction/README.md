# Early Diabetes Risk Prediction Using Machine Learning

This repository contains an educational multiclass machine-learning workflow adapted to the supplied clinical dataset.

## Dataset

Place the CSV at:

```text
data/diabetes.csv
```

The notebook expects the following columns:

- Identifiers: `ID`, `No_Pation`
- Predictors: `Gender`, `AGE`, `Urea`, `Cr`, `HbA1c`, `Chol`, `TG`, `HDL`, `LDL`, `VLDL`, `BMI`
- Target: `CLASS`

The uploaded dataset contains 1,000 records. The observed target labels are `N`, `P`, and `Y`. **Confirm the official meaning of these labels from the dataset's original documentation before making clinical claims.** The notebook treats them as three distinct classes and does not assume that `P` means prediabetes.

## Project structure

```text
diabetes-risk-prediction-adapted/
├── data/
│   └── diabetes.csv
├── Diabetes_Risk_Prediction_Adapted.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Setup

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

Open `Diabetes_Risk_Prediction_Adapted.ipynb` and run the cells from top to bottom.

## Methodology

- Exploratory data analysis and identifier audit
- Exclusion of `ID` and `No_Pation` from model features
- Median imputation, scaling, and one-hot encoding inside pipelines
- Patient-group-aware stratified train/test split and cross-validation
- Comparison of Logistic Regression, KNN, Random Forest, Extra Trees, and soft voting
- Model selection using training cross-validation macro F1
- Held-out test evaluation with multiclass metrics and confusion matrix
- HbA1c sensitivity check and permutation importance

## Important limitations

This is an educational project, not a medical diagnostic system. Repeated patient identifiers and conflicting labels require investigation. The meaning of `N`, `P`, and `Y` must be confirmed from the dataset source. HbA1c may be closely related to target assignment, so the notebook includes a sensitivity check without HbA1c. No clinical claims should be made without independent external validation.
