
# 💰 SmartPremium – Insurance Premium Prediction Using Machine Learning


<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/XGBoost-189B55?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
</p>


---

## 📌 Project Overview

SmartPremium is a Machine Learning-based project developed to predict insurance premium amounts using customer and policy-related information.

The project implements multiple regression algorithms, compares their performance using Root Mean Squared Error (RMSE), and selects the best-performing model for prediction.

XGBoost achieved the lowest RMSE among the evaluated models. A Streamlit application provides an interactive interface for generating insurance premium predictions.

---

## 🎯 Project Objectives

- Analyze customer and insurance-related data.
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess the dataset.
- Apply machine learning regression algorithms.
- Compare model performance using RMSE.
- Select the best-performing regression model.
- Develop an interactive prediction application.

---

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

---

## ⚙️ Technical Approach

### 1. Data Loading
Loaded the insurance dataset using Pandas.

### 2. Exploratory Data Analysis
Explored feature distributions and dataset characteristics.

### 3. Data Cleaning
Identified and handled missing values.

### 4. Data Preprocessing
Applied numerical and categorical imputation using SimpleImputer.

### 5. Categorical Encoding
Used OneHotEncoder to transform categorical variables.

### 6. Model Training
Implemented and trained four regression algorithms.

### 7. Model Evaluation
Compared model performance using Root Mean Squared Error (RMSE).

### 8. Best Model Selection
Selected XGBoost based on its lowest RMSE.

### 9. Model Saving
Saved trained model artifacts using Joblib.

### 10. Application Development
Built an interactive Streamlit application for insurance premium prediction.

---

## 📈 Model Performance & Results

Four regression algorithms were evaluated.

| Algorithm | RMSE |
|---|---:|
| Linear Regression | 863.3382 |
| Decision Tree | 1233.3456 |
| Random Forest | 859.1960 |
| **XGBoost** | **847.8424** |

### 🏆 Best Performing Model: XGBoost

XGBoost achieved the lowest RMSE of **847.8424** among the four evaluated algorithms.

A lower RMSE indicates better prediction performance on the evaluated dataset.

---

## 🛠️ Technologies & Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Data Preprocessing | SimpleImputer, OneHotEncoder |
| Model Saving | Joblib |
| Visualization | Matplotlib, Seaborn |
| Application | Streamlit |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

```text
SmartPremium_backup/
│
├── app/
│   └── streamlit_app.py
│
├── models/
│   └── model_results.pkl
│
├── requirements.txt
├── README.md
└── ...
```

*Note: Adjust the folder and file names above if your actual repository structure is different.*

---

## 💡 Key Skills Demonstrated

- Exploratory Data Analysis
- Data Cleaning and Preprocessing
- Missing Value Imputation
- Categorical Feature Encoding
- Regression Model Development
- Model Evaluation and Comparison
- XGBoost
- Model Serialization
- Streamlit Application Development
- Git and GitHub

---

## 🌍 Potential Real-World Applications

- Insurance premium estimation
- Customer risk analysis support
- Insurance pricing analysis
- Data-driven decision support
- Understanding factors associated with insurance premiums

*This project is an educational machine learning application and is not a substitute for professional insurance underwriting.*

---

## 🚀 Future Improvements

- Experiment with additional regression algorithms.
- Perform hyperparameter tuning.
- Improve prediction performance.
- Add more interactive visualizations.
- Enhance the Streamlit user interface.

---

## 👨‍💻 Author

<div align="center">

### Vinayak Kumar

**JUNIOR DATA SCIENTIST**

<a href="https://github.com/kumarvinayak10012004-glitch">GitHub</a>
&nbsp; · &nbsp;
<a href="https://www.linkedin.com/in/vinayak-kumar-561757377/">LinkedIn</a>
&nbsp; · &nbsp;
<a href="https://kumarvinayak10012004-glitch.github.io/vinayak-portfolio/">Portfolio</a>
&nbsp; · &nbsp;
<a href="mailto:kumarvinayak10012004@gmail.com">Email</a>

</div>

---

<p align="center">
  <b>LEARN • EXPERIMENT • BUILD • IMPROVE</b>
  <br/>
  ⭐ If you find this project useful, consider giving it a star!
</p>
