# Machine Learning Analysis of Under-Five Vital Status in Ethiopia

## Project overview

This project compares seven machine learning algorithms for classifying observed vital status (alive or deceased at interview) among children aged 0–59 months using data from the 2024–2025 Ethiopia Demographic and Health Survey (EDHS).

## Analysis objectives

- Compare the classification performance of seven machine learning algorithms.
- Evaluate model performance using discrimination, calibration, and classification metrics.
- Examine predictor contributions using SHAP-based interpretability.
- Conduct household-level and restricted-sample sensitivity analyses.

## Main analysis

The primary analysis compares Logistic Regression, Random Forest, Gradient Boosting, Support Vector Machine, K-Nearest Neighbors, Gaussian Naive Bayes, and XGBoost.

Gradient Boosting was selected as the final model, with performance interpreted alongside Logistic Regression and uncertainty in the comparative metrics.

## Repository contents

- `EDHS_Child_Vital_Status_Analysis_Cleaned_No_Duplicates.ipynb`: cleaned analysis notebook.

## Data availability

The EDHS microdata are not included in this repository. Researchers should obtain access through the official DHS Program data request process.

## Reproducibility

The notebook documents the analysis workflow. Access to the required datasets and compatible software packages is necessary to reproduce the results.

## Author
Chalachew Gashu Animut
Department of Statistics
College of Natural and Computational Science 
Oda Bultum University 
Chiro, Ethiopia 
