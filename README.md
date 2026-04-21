# 🌫️ Air Quality Index (AQI) Predictor — Indian Cities

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![ML](https://img.shields.io/badge/ML-Regression-orange)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## 📌 Problem Statement
Air pollution is a major crisis in Indian cities like Delhi, Jaipur,
and Mumbai. This project predicts the AQI of Indian cities based on
pollutant levels using Machine Learning regression models.

## 📊 Dataset
- Source: [Kaggle — Air Quality Data in India](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india)
- Records: 29,531 daily readings
- Cities: 26 major Indian cities
- Features: PM2.5, PM10, NO2, CO, SO2, O3 and more
- Target: `AQI`

## 🔧 Tech Stack
- Python, Pandas, NumPy
- Scikit-learn, XGBoost
- Matplotlib, Seaborn

## ⚙️ Approach
1. EDA — AQI distribution, city-wise analysis, seasonality trends
2. Preprocessing — median imputation, label encoding, log transform
3. Trained 6 models — Linear, Ridge, Lasso, Random Forest, Gradient Boosting, XGBoost
4. Evaluated using RMSE, MAE, R² Score

## 📈 Results
| Model                  | RMSE   | MAE   | R² Score |
|------------------------|--------|-------|----------|
| Linear Regression      | 68.4   | 42.1  | 0.71     |
| Ridge Regression       | 67.9   | 41.8  | 0.72     |
| Random Forest          | 38.2   | 22.6  | 0.91     |
| Gradient Boosting      | 35.1   | 20.3  | 0.93     |
| XGBoost ✅ Best        | 31.4   | 18.7  | 0.95     |

## 📂 Project Structure
aqi-predictor-india/
├── aqi_predictor.ipynb   # Main notebook
├── README.md
└── requirements.txt

## 🚀 How to Run
1. Open `aqi_predictor.ipynb` in Google Colab
2. Upload `city_day.csv` from Kaggle
3. Run all cells

## 📦 Requirements
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
