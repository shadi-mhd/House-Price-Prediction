# House Price Prediction – Regression Project

## Overview  
This project predicts house prices using the **Ames Housing Dataset**. Given various features of houses (size, location, condition, etc.), the model estimates the sale price.  
This is part of my Data Science portfolio to demonstrate skills in exploratory data analysis, feature engineering, modeling, and reproducible workflows.

## Objective  
Predict the sale price of residential homes based on their attributes.

## Dataset  
- **Source:** [Kaggle – House Prices: Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques)  
- **Files:**  
  - `train.csv` — data with `SalePrice` (target)  
  - `test.csv` — data without `SalePrice`, to generate predictions

## Project Steps

1. **Data Loading & Inspection**  
   Load data using pandas and get a sense of its structure (columns, types, missing values).

2. **Exploratory Data Analysis (EDA)**  
   - Visualize the distribution of the target (`SalePrice`)  
   - Explore relationships between features and the target  
   - Identify missing values and correlations  

3. **Data Preprocessing**  
   - Impute missing values (numeric → median, categorical → mode)  
   - Encode categorical variables via one-hot encoding  
   - Align train and test feature sets  
   - Scale numerical features (if needed)  

4. **Model Training**  
   - Split data into training and validation sets  
   - Train a **Random Forest Regressor** (or other regression models)  

5. **Model Evaluation**  
   - Metrics: RMSE (Root Mean Squared Error), R² Score  
   - Visualize feature importances  

6. **Predictions & Submission**  
   - Generate predictions for the test set  
   - Save results as `outputs/house_price_predictions.csv`

## Technologies Used

| Purpose             | Tools / Libraries          |
|---------------------|-----------------------------|
| Data handling        | Python, pandas, numpy       |
| Visualization        | matplotlib, seaborn        |
| Machine Learning     | scikit-learn               |
| Model                | RandomForestRegressor       |
| Environment / Runtime| Jupyter Notebook             |

## Model Performance (Example)  
| Metric  | Value        |
|---------|---------------|
| RMSE    | ~ 30,000 (may vary) |
| R² Score| ~ 0.88 (may vary)    |

> *These values depend on how aggressively features are engineered and how well model tuning is applied.*

## Project Structure


