**# Diamond Price Prediction using Machine Learning**

## Overview
This project focuses on analyzing diamond characteristics and building a machine learning model to predict diamond prices. It combines exploratory data analysis (EDA), feature engineering, and regression modeling to understand key price drivers and achieve accurate predictions.

## Problem Statement
Diamond pricing depends on multiple attributes such as carat, cut, color, clarity, and dimensions. Manual price estimation is error-prone and inconsistent.  
The goal is to build a data-driven model that predicts diamond prices based on measurable features.

## Dataset
- Source: Public Diamonds Dataset
- Size: ~54,000 records
- Features:
  - Carat
  - Cut
  - Color
  - Clarity
  - Depth
  - Table
  - Dimensions (x, y, z)
  - Target: Price

## Tech Stack
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

## Exploratory Data Analysis (EDA)
- Analyzed price distribution and feature correlations
- Identified carat as the strongest predictor of price
- Detected and handled outliers in dimensions (x, y, z)
- Visualized categorical feature impact (cut, color, clarity) on price

## Data Preprocessing
- Removed invalid and zero-value dimensions
- Handled skewness using transformations
- Encoded categorical variables
- Scaled numerical features for model stability

## Model Development
- Trained regression models for price prediction
- Compared baseline and optimized models
- Evaluated using:
  - R² Score
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)

## Results
- Achieved strong predictive performance with minimal overfitting
- Carat, clarity, and cut were the most influential features
- Model generalizes well on unseen data

## Project Structure

├── Diamond_PP(EDA).ipynb
├── DiamondPricePrediction.ipynb
├── README.md


## How to Run
1. Clone the repository
2. Install dependencies:

3. Run notebooks in order:
- EDA notebook
- Model training notebook

## Future Improvements
- Deploy model using Flask or FastAPI
- Experiment with ensemble models (XGBoost, Random Forest)
- Add hyperparameter tuning with GridSearchCV
- Integrate real-time price prediction UI

## Author
Dinesh

