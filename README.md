# 💰 Loan Default Prediction Project

## 📌 Project Overview
This project predicts whether a loan applicant is likely to default or not using machine learning techniques. The goal is to help financial institutions assess risk and make better lending decisions.

---

## 📊 Problem Statement
Banks need to minimize financial losses by identifying applicants who are likely to default on loans. This project builds a predictive model to classify loan applicants as:
- Approved (No default)
- Rejected (Risk of default)

---

## 📂 Dataset
The dataset used is the Loan Prediction dataset from Kaggle, containing applicant information such as:
- Gender
- Marital status
- Education
- Income
- Loan amount
- Credit history
- Property area

---

## ⚙️ Data Preprocessing
The following steps were performed:
- Handled missing values using mode and median
- Converted categorical variables into numerical form
- Replaced inconsistent values (e.g., "3+" → 3)
- Scaled numerical features using StandardScaler

---

## 🤖 Machine Learning Model
Two models were tested:
- Logistic Regression (baseline model)
- Random Forest Classifier (improved model)

---

## 📈 Model Performance
- Logistic Regression Accuracy: **0.79 (79%)**
- Random Forest Accuracy: *(add your result here if tested)*

---

## 📊 Evaluation Metrics
The model was evaluated using:
- Accuracy Score
- Confusion Matrix
- Classification Report

---

## 🧠 Key Insights
- Credit history is a strong predictor of loan approval
- Applicants with stable financial background are more likely to be approved
- Data preprocessing significantly improves model performance

---

## 🚀 Tools & Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📌 Conclusion
This project demonstrates a complete machine learning workflow including data cleaning, preprocessing, model building, and evaluation. The model can assist banks in making better loan approval decisions.

---

## 👩‍💻 Author
Created by: Data Scientist Rose Mutuku (Kenya)  
Project Type: Machine Learning Portfolio Project