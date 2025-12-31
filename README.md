Car Price Prediction using Gradient Boosting
This project implements an end-to-end machine learning pipeline to predict the market value of used cars. By analyzing features such as vehicle age, mileage, fuel type, and brand, the system provides accurate price estimations using state-of-the-art Gradient Boosting algorithms.

Project Overview
The goal of this project is to compare different regression models to find the most accurate way to predict car prices.
Predicting car prices is challenging because the relationship between features (like brand prestige vs. mileage) is non-linear—something that traditional linear models struggle to capture.

Tech Stack
Language: Python

Environment: Google Colab 

Libraries: Pandas & NumPy: Data manipulation and cleaning.
Scikit-Learn: Standard preprocessing and Random Forest modeling.
XGBoost: Extreme Gradient Boosting for high-performance regression.
CatBoost: Optimized boosting for categorical variables (Brand, Fuel Type).
Matplotlib & Seaborn: Data visualization and error analysis.

Models Implemented
The project evaluates three primary models to determine which provides the lowest Mean Absolute Error (MAE):
Random Forest Regressor: A bagging ensemble model used as a baseline for stability.
XGBoost (eXtreme Gradient Boosting): A high-performance boosting model that uses regularization to prevent overfitting.
CatBoost Regressor: The primary model for this project, chosen for its ability to handle categorical text data (like "Transmission Type") natively without manual encoding.

Key Features
Automated Cleaning: Standardizes column names and handles missing values automatically.Categorical
Encoding: Uses One-Hot Encoding and CatBoost's native processing to handle non-numeric data.
Feature Importance: Includes visualizations to show which factors (e.g., Year vs. Engine Size) actually drive the car's price.Error 
Analysis: Uses $R^2$ Score and Mean Absolute Error (MAE) for evaluation.

Performance Visualization
The project generates two key plots:
Actual vs. Predicted Plot: A scatter plot showing how close the model's guesses are to the real market prices.
Top 10 Price Drivers: A horizontal bar chart identifying the most influential features in the dataset.

How to Use
Open the .ipynb file in Google Colab.
Run the first cell to upload your car dataset (CSV format).
The script will automatically clean the data and train the XGBoost and CatBoost models.
View the final Accuracy (R²) and Price Error metrics at the bottom of the output.
