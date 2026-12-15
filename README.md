# Model Training and Hyperparameter Optimization

## Project Overview
This project focuses on training, optimizing, and comparing multiple machine learning classification algorithms using the Titanic dataset. The objective is to identify the best-performing model through systematic evaluation and hyperparameter tuning.

## Dataset
- **Dataset:** Titanic Dataset
- **Target Variable:** Survived
- **Features:** Age, Fare, Sex, Embarked, Pclass

## Machine Learning Algorithms
1. Logistic Regression
2. Random Forest Classifier
3. Extra Trees Classifier
4. XGBoost Classifier

## Implementation Steps
- Data loading and preparation
- Training and testing data splitting
- Missing value handling
- Numerical feature scaling
- Categorical feature encoding
- Machine learning model training
- Hyperparameter optimization using GridSearchCV
- Stratified 5-Fold Cross Validation
- Model comparison and evaluation
- Champion model selection
- Model serialization using Joblib

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

## Visualizations
- ROC-AUC Curve Comparison
- Confusion Matrix for each model
- Model Performance Comparison Table

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Joblib

## Expected Deliverables
- Jupyter Notebook containing the complete implementation
- Model comparison table
- ROC-AUC curves
- Confusion matrices
- Serialized champion model (.joblib)

## Champion Model
The best-performing model will be selected based on validation ROC-AUC performance and evaluated on the held-out test dataset.

## Author
Nivetha

## Repository
This repository contains the implementation of model training, hyperparameter optimization, and performance evaluation.
