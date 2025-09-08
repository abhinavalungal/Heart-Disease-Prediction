<h1 align="center">Heart Disease Prediction Using Machine Learning</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue?logo=python" />
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikit-learn" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" />
</p>

---

## Project Overview  
This project implements a **machine learning model** to predict the presence of **heart disease** in individuals using health parameters.  
It is built in **Python** and employs **Logistic Regression** for binary classification (`Presence` or `Absence`).  

The goal is to build a **predictive system** that can assist in **early diagnosis** of heart disease based on medical attributes such as **age, sex, chest pain type, blood pressure, cholesterol**, and more.  

---

## Features  
- Uses a **public heart disease dataset** with 14 clinical features  
- Performs **data preprocessing** and **exploratory data analysis (EDA)**  
- Dataset split into **training & testing sets** with class balance maintained  
- Trains a **Logistic Regression model** for binary classification  
- Evaluates performance using **accuracy scores**  
- Includes a **predictive system** for new patient data  

---

## Tech Stack  
- Python  
- NumPy  
- Pandas  
- scikit-learn (sklearn)  

---

## Results  
- Training Accuracy: ~85%  
- Test Accuracy: ~82%  
- No significant overfitting → good generalization  

---

## Dataset  
The dataset contains clinical features such as:  
- Age  
- Sex  
- Chest Pain Type  
- Resting Blood Pressure  
- Cholesterol Levels  
- Fasting Blood Sugar  
- ECG Results  
- Exercise-Induced Angina  
- ...and more  

**Target Variable:**  
- `1` → Presence of Heart Disease  
- `0` → Absence of Heart Disease  

