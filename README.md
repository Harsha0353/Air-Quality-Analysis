Overview

Air Quality Analysis & Prediction using machine learning techniques. This project analyzes historical pollutant and meteorological data to classify and forecast air quality levels (Good, Moderate, Hazardous). It includes data preprocessing, handling missing values, feature engineering, and exploratory data analysis to uncover trends and patterns. Feature selection methods such as correlation, forward selection, and backward elimination were applied to improve model performance. Multiple models including Logistic Regression, Decision Tree, Random Forest, and SVM were trained and compared. Logistic Regression with forward feature selection achieved the best performance (~97.85% accuracy) with low mean squared error, making it the final model for reliable air quality prediction.

Objectives

1. Predict air quality for a given date using historical data
2. Classify air quality based on pollutant concentrations
3. Identify key pollutants affecting air quality
4. Compare multiple machine learning models and feature selection techniques

Dataset

Source: Kaggle
Size: ~25,000 – 35,000 records per dataset
Frequency: Hourly data (converted to daily during preprocessing)
Features include:
Pollutants: PM2.5, PM10, NO, NO2, NOx, NH3, CO, SO2, Ozone, etc.
Meteorological: Temperature, Humidity, Wind Speed, Pressure, etc.
Timestamp features (date, weekday)

Methodology

1. Data Preprocessing
   -> Handling missing values (threshold-based removal & interpolation)
   -> Converting timestamps to datetime format
   -> Aggregating hourly data into daily data
   -> Feature engineering (e.g., weekday extraction)
2. Exploratory Data Analysis (EDA)
   -> Distribution analysis (histograms)
   -> Time-series analysis (pollution trends)
   -> Correlation heatmaps
  -> Monthly and seasonal pattern analysis
3. Feature Selection Techniques
  -> Correlation-Based Selection
  -> Forward Feature Selection
  -> Backward Feature Elimination
4. Models Used
  -> Logistic Regression
  -> Decision Tree
  -> Random Forest
  -> Support Vector Machine (SVM)

Key Insights

1. PM2.5 and PM10 are major contributors to air pollution
2. Seasonal trends strongly influence air quality
3. Meteorological factors (wind speed, temperature) impact pollutant dispersion
4. Proper feature selection is critical for improving model performance
