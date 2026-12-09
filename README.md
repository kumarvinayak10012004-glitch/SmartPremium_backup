
# 💰 SmartPremium – Insurance Premium Prediction

<p align="center">
  <b>Machine Learning | Regression | XGBoost | Streamlit</b>
</p>

## 📌 Project Overview

SmartPremium is a machine learning-based application that predicts insurance premium amounts using customer and policy-related information.

The project implements and compares four regression algorithms to identify the best-performing model using Root Mean Squared Error (RMSE). XGBoost achieved the lowest RMSE among the evaluated models and was selected for prediction.

A Streamlit application provides an interactive interface for generating insurance premium predictions.

## 🎯 Problem Statement

Insurance premiums depend on multiple customer and policy-related factors, including age, income, health score, smoking status, previous claims, credit score, and policy type.

The objective of this project is to apply regression techniques to estimate insurance premium amounts from these features.

## 📊 Dataset Information

- **Dataset:** Kaggle Playground Series – Season 4, Episode 12
- **Target Variable:** `Premium Amount`
- **Problem Type:** Regression

### Features Used

- Age
- Gender
- Annual Income
- Health Score
- Smoking Status
- Exercise Frequency
- Previous Claims
- Vehicle Age
- Credit Score
- Insurance Duration
- Policy Type

## ⚙️ Project Workflow

1. **Data Loading:** Loaded the dataset using Pandas.
2. **Exploratory Data Analysis:** Examined feature distributions and dataset characteristics.
3. **Data Cleaning:** Identified and handled missing values.
4. **Preprocessing:** Applied numerical and categorical imputation.
5. **Categorical Encoding:** Used OneHotEncoder for categorical variables.
6. **Model Training:** Trained four regression algorithms.
7. **Model Evaluation:** Evaluated models using RMSE.
8. **Model Selection:** Selected XGBoost based on the lowest RMSE.
9. **Model Saving:** Saved model artifacts using Joblib.
10. **Deployment:** Developed a Streamlit prediction interface.

## 📈 Model Performance Comparison

Four regression algorithms were evaluated using Root Mean Squared Error (RMSE).

| Regression Model | RMSE |
|---|---:|
| Linear Regression | 863.3382 |
| Decision Tree | 1233.3456 |
| Random Forest | 859.1960 |
| **XGBoost** | **847.8424** |

### 🏆 Best Model: XGBoost

XGBoost achieved the lowest RMSE of **847.8424** among the four evaluated models.

This result indicates that XGBoost performed best on the evaluated dataset using the selected metric.

## 📏 Evaluation Metric

**Root Mean Squared Error (RMSE)**

RMSE measures the difference between actual and predicted values. A lower RMSE indicates better predictive performance.

## 🧠 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning and Preprocessing
- Missing Value Imputation
- Categorical Feature Encoding
- Regression Model Development
- Model Evaluation and Comparison
- XGBoost
- Model Serialization using Joblib
- Streamlit Application Development

## 🛠️ Technology Stack

| Category | Tools |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Model Saving | Joblib |
| Visualization | Matplotlib, Seaborn |
| Deployment Interface | Streamlit |
| Version Control | Git, GitHub |

## 💼 Potential Business Applications

- Insurance premium estimation
- Customer risk assessment support
- Insurance pricing analysis
- Data-driven decision support
- Understanding factors associated with premium amounts

*This project is an educational machine learning application and is not a substitute for professional insurance underwriting.*

## 📦 Project Deliverables

- Data preprocessing workflow
- Trained regression models
- Model performance comparison
- Saved model artifacts
- Streamlit-based prediction application

## ▶️ Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/kumarvinayak10012004-glitch/SmartPremium_backup.git
```

### 2. Navigate to the project directory

```bash
cd SmartPremium_backup
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
python -m streamlit run app/streamlit_app.py
```

## 👨‍💻 Author

**Vinayak Kumar**

- GitHub: [kumarvinayak10012004-glitch](https://github.com/kumarvinayak10012004-glitch)
- LinkedIn: [Vinayak Kumar](https://www.linkedin.com/in/vinayak-kumar-561757377/)
- Portfolio: [Data Science Portfolio](https://kumarvinayak10012004-glitch.github.io/vinayak-portfolio/)

---

⭐ If you find this project useful, consider giving it a star!
