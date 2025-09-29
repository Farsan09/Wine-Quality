## 🍷 Wine Quality Prediction using Linear and Ridge Regression
### 📌 Problem

Wine quality is often assessed manually by experts, which is subjective, time-consuming, and costly. The goal of this project is to build machine learning models to predict wine quality scores using physicochemical tests (e.g., acidity, sugar, alcohol content).

By automating this process, wineries and distributors can improve quality control, ensure consistency, and optimize production.

### 🛠️ Approach
### 🔹 Dataset

Source: Kaggle – Wine Quality Dataset

Size: ~6,400 samples (red & white wines)

Features: 11 physicochemical measurements (e.g., acidity, chlorides, alcohol)

Target: Wine quality score (0–10, integer ratings from human tasters)

### 🔹 Models

Linear Regression

Baseline model to predict quality.

Provides interpretable coefficients.

Ridge Regression

Linear regression with L2 regularization.

Prevents overfitting and handles correlated features better.

### 🔹 Workflow

Data cleaning: removed inconsistencies, standardized features.

Train/test split: 80/20.

Feature scaling: StandardScaler applied.

Evaluation metrics: RMSE, MAE, R².
