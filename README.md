
# AgriYield: Crop Yield Forecasting System

## Overview

* AgriYield (also referred to as SmartYield) is a machine learning-based regression system designed for field-level crop yield forecasting across agricultural zones in India.


* The system predicts crop yield in Quintals per Hectare (q/ha).


* It integrates satellite-derived vegetation indices, primarily the Normalized Difference Vegetation Index (NDVI), with ground-level environmental sensor data.



---

## Dataset & Features

* The dataset was sourced from Kaggle and contains approximately 1,625 records.


* It represents diverse agricultural zones across India and captures data for 30 different crop types.


* Key features retained for the final model include NDVI, rainfall, soil_moisture, and crop_type.


* Temperature, NDWI, GNDVI, and SAVI were removed during the preprocessing and exploratory data analysis phases due to redundancy or lack of correlation with the target variable.



---

## Methodology

### 1. Data Preprocessing

* Used an Isolation Forest algorithm to detect outliers in continuous sensor features.


* Conducted Variance Inflation Factor (VIF) analysis to check for multicollinearity.


* Data was divided using an 80-20 stratified split to preserve the proportional representation of crop types in the training and testing sets.



### 2. Exploratory Data Analysis (EDA)

* Employed the Shapiro-Wilk test, which confirmed all continuous features follow non-parametric distributions.


* Factor Analysis of Mixed Data (FAMD) and K-Means clustering were used to analyze the underlying data structure.



### 3. Modeling

* The project developed and evaluated several regression models, including Lasso, Ridge, Elastic Net, Decision Trees, Random Forest, XGBoost, and CatBoost.


* Baseline and tuned versions of ensemble models were tested using optimization techniques like Bayesian hyperparameter tuning.



---

## Key Findings

* CatBoost emerged as the best-performing model, achieving a Test R-squared of 0.9351 and a Test MAPE of 0.0259.


* Rainfall was identified as the single most influential predictor of crop yield, followed by NDVI.


* The CatBoost model natively handled the crop type as a categorical variable, which simplified the process and improved model interpretability.



---

## Deployment

* The project includes an interactive website where agricultural stakeholders can receive automated yield estimates.


* Users can manually input field data such as rainfall, soil moisture, and crop type.


* For vegetation health, users can either manually input an NDVI value or upload satellite images to calculate the metric directly on the platform.
