# 🚦 Accident Severity Prediction using Scikit-learn Pipelines

## 📌 Project Overview
Road accidents are a major public safety concern. Predicting accident severity can help authorities, emergency services, and policymakers take preventive measures and improve response strategies.

This project uses **Scikit-learn Pipelines** to build an **end-to-end machine learning system** that predicts **accident severity** based on road, environmental, and vehicle-related factors.

The focus is on:
- Clean preprocessing
- Avoiding data leakage
- Production-ready ML workflow

---

## 🎯 Problem Statement
Given accident-related features such as:
- Road surface type
- Weather conditions
- Lighting conditions
- Vehicle and driver attributes  

Predict the **severity of the accident** (e.g., Slight, Serious, Fatal).

---

## 🧠 Machine Learning Approach
- **Problem Type:** Classification  
- **Algorithm Used:** Logistic Regression  
- **Pipeline Used:**  
  - Categorical Encoding (OneHotEncoder)
  - Numerical Scaling (StandardScaler)
  - Classification Model (Logistic Regression)

---

## 🗂️ Dataset Description
The dataset contains:
- Road characteristics
- Environmental conditions
- Accident severity labels

Categorical and numerical features are handled separately using a **ColumnTransformer**.

---

## ⚙️ Project Workflow
1. Data Loading
2. Data Cleaning
3. Feature Selection
4. Train-Test Split
5. Preprocessing using Pipelines
6. Model Training
7. Model Evaluation
8. Model Saving using Pickle
9. Prediction on New Data

---

## 🧩 Pipeline Architecture
The pipeline ensures:
- No data leakage
- Consistent preprocessing
- Easy deployment

### Pipeline Components:
- **OneHotEncoder** → Categorical features  
- **StandardScaler** → Numerical features  
- **LogisticRegression** → Classification model  

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Streamlit (for deployment)

---

## 📊 Model Evaluation Metrics
- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score

---