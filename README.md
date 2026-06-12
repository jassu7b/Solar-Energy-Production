# Solar Energy Production

## Project Overview
This project focuses on predicting solar energy production using historical weather and environmental data through Machine Learning techniques. The goal is to develop an accurate predictive model that can help optimize energy planning, improve grid management, and support sustainable energy utilization.

## Problem Statement
Accurate forecasting of solar energy generation is essential for efficient power distribution and renewable energy management. This project leverages weather-related parameters to predict solar power output and identify the factors that most influence energy production.

## Dataset
The dataset contains solar energy generation and weather-related features. Detailed information regarding the dataset with respect to each column is given in "description.txt" .

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost

## Project Workflow
### 1. Data Collection
- Imported and examined the solar energy dataset.
- Verified data quality and feature relevance.

### 2. Data Preprocessing
- Handled missing values and outliers.
- Removed duplicate records.
- Performed feature encoding and scaling where necessary.

### 3. Exploratory Data Analysis (EDA)
- Analyzed energy production trends over time.
- Studied relationships between weather conditions and solar output.
- Visualized patterns using statistical plots and charts.

### 4. Feature Engineering
- Selected the most relevant predictors.
- Generated additional features to improve model performance.

### 5. Model Development
- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

### 6. Hyperparameter Tuning
- Applied GridSearchCV for model optimization.
- Improved prediction accuracy and model generalization.

### 7. Model Evaluation
Evaluated models using :
- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

## Results
- Best Model : Random Forest Regressor
- Accuracy : 99.60%

## Author
Bhoday Jasmeet Singh
