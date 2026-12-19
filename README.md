
# Diabetes Prediction System Using Machine Learning

## Project Overview
This project focuses on predicting diabetes using machine learning classification algorithms. It was developed using **Altair AI Studio (RapidMiner)** as part of my M.Sc. Data Science coursework at Lovely Professional University.

The project compares three machine learning algorithms to evaluate their performance in diabetes prediction.

## Dataset
- **Dataset:** Pima Indians Diabetes Dataset
- **Total Records:** 768
- **Attributes:** 8 input features and 1 target variable
- **Target Variable:** Outcome (0 = Non-Diabetic, 1 = Diabetic)

## Data Preprocessing
The following preprocessing steps were performed:
1. Renaming attributes
2. Identifying missing values
3. Replacing missing values using mean imputation
4. Data normalization
5. Setting the target variable using Set Role

## Machine Learning Algorithms
- Decision Tree
- Random Forest
- Naïve Bayes

## Model Evaluation
All three models were evaluated using **10-Fold Stratified Cross-Validation**.

| Algorithm | Accuracy |
|---|---:|
| Decision Tree | 71.48% |
| Random Forest | 73.83% |
| Naïve Bayes | 74.75% |

**Naïve Bayes achieved the highest accuracy (74.75%)** among the three models in this experiment.

## Tools and Technologies
- Altair AI Studio (RapidMiner)
- Machine Learning
- Classification
- Data Preprocessing
- Cross-Validation

## Project Files
- `Process.rmp` – Machine learning workflow
- `pima-indians-diabetes.csv` – Dataset
- `Diabetes_Prediction_Project_Report.pdf` – Project report
- `screenshots/` – Workflow and model evaluation screenshots

## Conclusion
This project provided practical experience in data preprocessing, classification algorithms, cross-validation, and model evaluation. It also helped compare the performance of different machine learning models.

**Note:** This is an academic machine learning project and is not intended for clinical diagnosis.
