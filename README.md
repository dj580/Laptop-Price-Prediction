# Laptop Price Prediction

## Project Overview
This project predicts laptop prices using machine learning techniques. It includes data exploration, feature engineering, and model evaluation with Linear Regression, Random Forest, and XGBoost. The project provides insights into key features that influence laptop pricing.

## Dataset
The dataset contains laptop specifications and pricing information, including:
- Company, Product, TypeName
- Screen Size, Resolution, Touchscreen, IPS Panel, Retina Display
- RAM, CPU details, Storage, GPU details, Operating System
- Target: Price in Euros

## Exploratory Data Analysis (EDA)
- Distribution of prices, RAM, storage, CPU, GPU, and screen features
- Impact of features like touchscreen, IPS panel, and Retina display on price
- Correlation and pairplots to identify relationships

## Feature Engineering
- Binary encoding for Touchscreen, IPS Panel, and Retina Display
- Calculated ScreenSize, Pixels Per Inch (PPI), and Total Storage
- One-hot encoding for categorical features

## Modeling
- Linear Regression
- Random Forest Regressor (Tuned)
- XGBoost Regressor (Tuned)

**Best Model:** Tuned XGBoost with R² = 0.90

## Key Insights
- RAM, CPU, storage, and display features strongly affect pricing
- Premium brands and advanced features increase cost
- Useful for e-commerce pricing, recommendations, and market analysis

## How to Run
1. Clone the repository
2. Load the dataset in the provided Jupyter Notebook
3. Execute cells to explore, preprocess, and train models
4. Predict laptop prices using trained models

## License
This project is for educational purposes.
