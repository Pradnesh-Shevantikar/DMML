
README – Data Mining and Machine Learning Project

Project Title: Prediction of Life Expectancy and Online News Popularity using Machine Learning Techniques  
Author: Pradnesh Amar Shevantikar
Student ID: 23426845  
Course: MSc. Data Analytics – National College of Ireland  
Module: Data Mining and Machine Learning  
Lecturer: Prof. Jaswinder Singh  
Date: May 5, 2025

---

Project Structure

This project includes two main notebooks:

1. Expectancy of life.ipynb – Life Expectancy Prediction (Regression Task)  
2. Popularity news.ipynb – Online News Popularity Classification (Classification Task)

---

Problem Statements

Life Expectancy Prediction
- Goal: Predict a country's life expectancy based on socioeconomic and health-related indicators from the WHO dataset (2000–2015).
- Techniques Used: Support Vector Regression (SVR), Random Forest Regressor
- Evaluation Metrics: RMSE, MAE, R² Score

Online News Popularity Prediction
- Goal: Predict if an online article will be "popular" (>1400 shares) using features like word count, keywords, etc.
- Techniques Used: Logistic Regression, K-Nearest Neighbors (KNN)
- Evaluation Metrics: Accuracy, Precision, Recall, F1-Score, ROC-AUC

---

Methodology

 1. Data Preprocessing
- Life Expectancy Dataset:
  - Missing value imputation (mean/median)
  - Categorical encoding for 'Status'
  - Feature scaling using StandardScaler
  - Feature correlation analysis and selection
- News Popularity Dataset:
  - Removal of irrelevant features like url and timedelta
  - Binary target creation (popular vs not popular)
  - Feature scaling and class balancing using SMOTE

 2. Modeling & Evaluation
- Regression models were evaluated using RMSE, MAE, and R².
- Classification models were evaluated using confusion matrices, ROC curves, and classification metrics.

---

Key Findings

- Life Expectancy:  
  Random Forest outperformed SVR with better generalization and robustness. Key predictors included HIV/AIDS prevalence, schooling, and adult mortality.

- News Popularity:  
  Logistic Regression showed higher overall performance than KNN across all metrics post-SMOTE and GridSearchCV tuning.

---

Requirements

- Python ≥ 3.8  
- Libraries:
  pandas, numpy, matplotlib, seaborn, sklearn , imblearn, warnings

Install dependencies using:
pip install -r requirements.txt

---

Files Included

| File                              | Description                                             |
|-----------------------------------|-----------------------------------------------------|
| Life Expectancy.ipynb             | Notebook for Life Expectancy prediction task        |
| Online News Popularity.ipynb      | Notebook for News Popularity classification task    |
| README.txt                        | This file                                           |

---

Future Work

- Extend models with XGBoost or LightGBM for potentially higher performance.
- Explore time series forecasting for life expectancy.
- Apply NLP techniques for deeper content analysis of news data.
