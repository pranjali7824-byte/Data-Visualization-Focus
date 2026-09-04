# Data-Visualization-Focus
# House Price Prediction using Machine Learning

This project focuses on building a predictive regression model to estimate residential house prices based on various structural and socioeconomic features. 

## 📊 Business Problem
Accurately estimating real estate values is crucial for buyers, sellers, and financial institutions looking to approve mortgages. This project analyzes property features (such as location, size, number of rooms, and age of the property) to build an automated valuation system.

## 🛠️ Tech Stack & Libraries Used
- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn (Linear Regression / Random Forest Regressor)

## 🚀 Project Workflow

### 1. Exploratory Data Analysis (EDA)
- Analyzed relationships between independent variables (e.g., square footage, location) and the target variable (Price).
- Handled missing values, treated extreme outliers, and checked for multicollinearity using correlation matrices.

### 2. Feature Engineering & Preprocessing
- Transformed categorical variables (like neighborhoods or property types) using One-Hot Encoding.
- Applied feature scaling (StandardScaler/MinMaxScaler) to normalize continuous variables for better model performance.

### 3. Model Training & Evaluation
- Built and trained regression models to predict continuous housing prices.
- Split the dataset into training and testing sets (80/20 split).
- Evaluated performance using regression metrics: **R-squared (R²)**, **Mean Absolute Error (MAE)**, and **Root Mean Squared Error (RMSE)**.

## 📂 Repository Structure
- `House price prediction.ipynb`: Main Jupyter notebook containing data analysis, feature engineering, and modeling code.
- `README.md`: Project documentation.

