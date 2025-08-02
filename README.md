
# 🌧️ Rainfall Prediction using Machine Learning

## 📌 Overview

This project applies supervised machine learning techniques to predict whether it will rain tomorrow based on meteorological data. It utilizes classification algorithms including XGBoost, and handles class imbalance using SMOTE (Synthetic Minority Over-sampling Technique).

---

## 🎯 Objective

To accurately predict rainfall events using past weather conditions and optimize model performance using advanced techniques like SMOTE and feature engineering.

---

## 📊 Dataset

- Source: Rainfall dataset from Kaggle or Australian weather data
- Features include:
  - Temperature, humidity, wind speed, pressure, evaporation, sunshine, etc.
- Target: `RainTomorrow` (Yes/No)

---

## 🔍 Workflow

### 1. Data Preprocessing
- Checked for nulls and cleaned data
- Categorical encoding and feature scaling
- Dealt with class imbalance using `imblearn.over_sampling.SMOTE`

### 2. Model Building
- Trained classifiers like:
  - Logistic Regression
  - Random Forest
  - XGBoost

### 3. Evaluation
- Accuracy, precision, recall, F1-score
- Confusion matrix and ROC-AUC curves

---

## ✅ Results

- Best accuracy and balanced performance achieved with XGBoost after SMOTE balancing.
- Visualizations aided in understanding feature distributions and correlations.

---

## 🛠️ Technologies Used

- Python (Jupyter Notebook)
- Libraries:
  - numpy, pandas
  - matplotlib, seaborn
  - scikit-learn
  - imbalanced-learn
  - xgboost

---

## 📁 Repository Structure

```
rainfall-prediction/
│
├── Rainfall_Prediction_ROS.ipynb       # Main notebook
├── README.md                           # Project documentation
└── requirements.txt                    # Python dependencies
```

---

## 🚀 How to Run

1. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the notebook in Jupyter:
   ```bash
   jupyter notebook Rainfall_Prediction_ROS.ipynb
   ```

3. Load the dataset as instructed in the notebook.

---

## 📬 Contact

- 📧 your-email@example.com
- 💼 LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)
- 🧑‍💻 GitHub: [Your GitHub](https://github.com/yourusername)

---

## ⚠️ Disclaimer

This is an academic machine learning project and not intended for operational meteorological forecasting.

---
