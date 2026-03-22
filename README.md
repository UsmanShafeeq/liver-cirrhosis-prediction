# 🩺 Liver Cirrhosis Prediction using Machine Learning

## 📌 Problem Statement
The goal of this project is to predict **Liver Cirrhosis Status**  
(**No Cirrhosis, Compensated, Decompensated**) using clinical and demographic data.

---

## 📊 Dataset Overview
- 🔢 Total Records: 100 Patients  
- 📁 Features: 37 Clinical + Demographic Features  
- 🎯 Target: `Cirrhosis_Status`

### Key Features:
- Age, Gender, BMI  
- Alcohol Consumption, Smoking Status  
- Hepatitis B & C  
- Diabetes, Hypertension  
- Liver Function Tests (AST, ALT, Bilirubin, etc.)  
- MELD Score, Fibrosis Stage, Child-Pugh Class  

---

## ⚙️ Project Workflow

### 1️⃣ Data Preprocessing
- Handling missing values  
- Encoding categorical features  
- Feature scaling using StandardScaler  

### 2️⃣ Exploratory Data Analysis (EDA)
- Data distribution analysis  
- Correlation analysis  
- Feature importance insights  

### 3️⃣ Feature Engineering
- Selection of important clinical features  
- Encoding categorical variables  
- Normalization of numerical values  

### 4️⃣ Model Building
Applied **9 Machine Learning Algorithms**:

- Logistic Regression  
- Decision Tree  
- Random Forest  
- Gradient Boosting  
- XGBoost  
- LightGBM  
- K-Nearest Neighbors (KNN)  
- Support Vector Machine (SVM)  
- Extra Trees Classifier  

---

## 📈 Model Performance

| Model                | Accuracy (%) |
|---------------------|-------------|
| Random Forest       | 100%        |
| Gradient Boosting   | 100%        |
| XGBoost             | 100%        |
| LightGBM            | 100%        |
| Decision Tree       | 100%        |
| Extra Trees         | 100%        |
| Logistic Regression | High        |
| SVM                 | High        |
| KNN                 | High        |

> ⚠️ Note: 100% accuracy may indicate a small dataset or overfitting.

---

## 🧠 Prediction System

This project includes a function to predict cirrhosis status:

```python
predict_cirrhosis(patient_data)
