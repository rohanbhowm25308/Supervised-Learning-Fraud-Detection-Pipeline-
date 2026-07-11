# Supervised-Learning-Fraud-Detection-Pipeline-
AI-powered Fraud Detection Pipeline built using Machine Learning techniques. Implements SMOTE for handling class imbalance, Logistic Regression and Random Forest for classification, and evaluates performance using Precision, Recall, and ROC-AUC to accurately identify fraudulent credit card transactions.

#  Fraud Detection Pipeline using Machine Learning

##  Project Overview

Fraudulent financial transactions pose a significant challenge to businesses and financial institutions. This project develops a Machine Learning-based Fraud Detection Pipeline capable of identifying fraudulent credit card transactions from highly imbalanced data.

The project leverages advanced data preprocessing techniques, including SMOTE (Synthetic Minority Oversampling Technique), and compares the performance of Logistic Regression and Random Forest classifiers using industry-standard evaluation metrics.

---

##  Objectives

* Detect fraudulent credit card transactions.
* Handle highly imbalanced datasets using SMOTE.
* Train and evaluate multiple classification models.
* Compare model performance using Precision, Recall, and ROC-AUC.
* Identify the most effective model for fraud detection.

---

##  Dataset Information

* Dataset: Credit Card Fraud Detection Dataset
* Total Records: 284,807
* Features: 31
* Target Variable: `Class`

  * `0` → Legitimate Transaction
  * `1` → Fraudulent Transaction

The dataset is highly imbalanced, making fraud detection a challenging classification problem.

---

##  Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Imbalanced-Learn (SMOTE)
* Jupyter Notebook

---

##  Project Workflow

### 1. Data Loading

* Import dataset
* Explore dataset structure
* Analyze feature distributions

### 2. Data Preprocessing

* Feature and target separation
* Train-test split
* Class imbalance analysis

### 3. SMOTE Implementation

* Oversampling minority fraud class
* Creating a balanced training dataset

### 4. Model Training

* Logistic Regression
* Random Forest Classifier

### 5. Model Evaluation

Models are evaluated using:

* Precision
* Recall
* ROC-AUC Score
* Classification Report

---

##  Model Performance

| Model               | Precision | Recall | ROC-AUC |
| ------------------- | --------- | ------ | ------- |
| Logistic Regression | 0.118     | 0.898  | 0.943   |
| Random Forest       | 0.835     | 0.827  | 0.913   |

---

##  Key Findings

### Logistic Regression

* Highest Recall (0.898)
* Excellent at identifying fraudulent transactions
* Generates more false positives

### Random Forest

* High Precision (0.835)
* Significantly fewer false alarms
* Balanced overall performance

---

##  Conclusion

The Fraud Detection Pipeline successfully identified fraudulent transactions using supervised machine learning techniques.

Logistic Regression achieved the highest Recall score, making it highly effective for detecting fraud cases. Random Forest achieved substantially higher Precision, reducing false positive predictions and providing more reliable classifications.

The project demonstrates the importance of handling imbalanced datasets using SMOTE and evaluating models using Precision, Recall, and ROC-AUC rather than relying solely on Accuracy.

---

##  Future Enhancements

* Hyperparameter Tuning
* XGBoost Implementation
* Real-Time Fraud Detection System
* Deployment using Flask or Streamlit
* Interactive Fraud Monitoring Dashboard

---

##  Author

Rohan Bhowmik
Data Science | AI/ML | Web Devloper

Developed as part of a Data Science Industrial Training Project focused on Machine Learning, Classification Algorithms, and Fraud Analytics.
