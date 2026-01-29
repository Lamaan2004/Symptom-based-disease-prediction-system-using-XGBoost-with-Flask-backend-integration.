# Disease Prediction System using XGBoost

## Overview
This project implements an end-to-end disease prediction system that analyzes symptom-based inputs to predict probable diseases. The system uses a tree-based ensemble learning model (XGBoost) and is deployed through a Flask web application to provide an interactive and user-friendly interface.

The objective of this project is to demonstrate the complete machine learning workflow, from data preprocessing and model training to deployment and real-world usability.

---

## Problem Statement
Healthcare datasets often contain structured symptom information that can be leveraged to assist in early disease identification. The goal of this project is to build a machine learning model that can learn patterns from symptom data and predict likely diseases to support data-driven health insights.

---

## Dataset
- Type: Symptom-based medical dataset  
- Features: Binary or categorical indicators representing symptoms  
- Target: Disease label  

(*Dataset used for educational and analytical purposes only*)

---

## Approach
1. Data cleaning and preprocessing  
2. Feature encoding and transformation  
3. Model training using XGBoost (ensemble learning)  
4. Model evaluation using appropriate classification metrics  
5. Integration of trained model into a Flask web application  

---

## Model
- Algorithm: XGBoost (Gradient Boosted Decision Trees)
- Type: Multi-class classification
- Reason for selection:
  - Handles non-linear relationships effectively
  - Performs well on structured tabular data
  - Reduces overfitting through boosting

---

## Application Features
- Symptom-based disease prediction
- Personalized health recommendations
- Integrated chatbot for basic guidance
- BMI calculator
- Hospital locator using Google Maps API

---

## Tools & Technologies
- Python
- XGBoost
- Pandas, NumPy
- Flask
- MongoDB
- HTML, CSS, JavaScript

---

## Project Structure
