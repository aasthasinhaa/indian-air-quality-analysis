# Indian Air Quality Analysis & AQI Prediction

## Project Overview
This project focuses on analysing air pollution patterns across Indian cities and predicting the Air Quality Index (AQI) using Machine Learning.

The project combines data preprocessing, exploratory analysis, machine learning and interactive Power BI dashboards to understand air quality trends.

## Objectives
- Analyse air pollution levels across Indian cities.
- Study major pollutants such as PM2.5, PM10, NO2 and SO2.
- Identify variations in AQI across cities.
- Build and compare machine learning models for AQI prediction.
- Present insights through interactive Power BI dashboards.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Power BI

## Project Workflow
1. Dataset loading and exploration
2. Data cleaning and preprocessing
3. Feature engineering
4. Training and testing data preparation
5. Machine learning model development
6. Model evaluation and comparison
7. Power BI dashboard development

## Machine Learning Models
- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

## Model Performance

| Model | MAE | R² Score |
|---|---:|---:|
| Linear Regression | 24.14 | 0.841 |
| Random Forest | 20.69 | 0.824 |
| XGBoost | 20.30 | 0.850 |

XGBoost achieved the highest R² score among the three models.

## Power BI Dashboards

### 1. AQI Overview
![AQI Overview](AQI_Overview.png)

### 2. Pollutant Analysis
![Pollutant Analysis](Pollutant_Analysis.png)

### 3. City-Wise Air Quality Analysis
![City-Wise Analysis](City_Wise_Analysis.png)

## Project Files
- `Indian_Air_Quality_Analysis.ipynb` – Python notebook containing data preprocessing and machine learning implementation.
- Dashboard PNG files – Visual representation of the Power BI analysis.

## Conclusion
This project provided practical experience in data cleaning, feature engineering, machine learning model evaluation and data visualization while exploring air quality patterns across Indian cities.
