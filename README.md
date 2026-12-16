# Loan Approval Prediction

## Project Overview
This project uses Machine Learning algorithms to predict whether a loan application is likely to be approved or rejected based on applicant information.

## Dataset
- Original dataset: 614 records
- Total features: 13
- Target variable: Loan_Status
- Target classes: Y (Approved), N (Rejected)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Missing Value Analysis
4. Data Cleaning
5. Data Visualization
6. Train-Test Split
7. Data Preprocessing Pipeline
8. Model Training
9. Model Evaluation
10. Confusion Matrix
11. Model Comparison
12. Prediction on a New Applicant

## Machine Learning Algorithms
- Logistic Regression
- Decision Tree
- Random Forest

## Preliminary Model Comparison

| Model | Accuracy |
|---|---:|
| Logistic Regression | 86.18% |
| Random Forest | 85.37% |
| Decision Tree | 82.11% |

Logistic Regression achieved the highest accuracy among the three evaluated models.

## Model Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Project Structure
```text
Loan_Approval_Prediction/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── Loan_Approval_EDA.ipynb
├── models/
│   ├── loan_approval_model.pkl
│   ├── decision_tree_model.pkl
│   └── random_forest_model.pkl
├── images/
├── README.md
└── requirements.txt
```

## Disclaimer
This project is for educational purposes only. Predictions are not actual financial or banking decisions.
