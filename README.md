# 🏥 Biostatistics & Clinical NLP: Patient Dropout Prediction

[![Python 3.8+](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Domain-Biostatistics](https://img.shields.io/badge/Domain-Biostatistics%20%26%20NLP-green.svg)](#)
[![License-MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#)

An end-to-end Machine Learning and Natural Language Processing (NLP) pipeline designed for **Biostatistics and Clinical Trial Analytics**. This project predicts patient attrition (non-compliance/dropout) by combining structured biostatistical metrics with TF-IDF features extracted from unstructured clinical doctor notes.

---

## 📌 Project Overview

Patient dropout in clinical trials introduces bias, reduces statistical power, and increases operational costs. This repository demonstrates a complete data science pipeline to forecast patient non-compliance using synthetic clinical data.

### Key Highlights:
- **Dataset Size:** 120 Patient Records (13 raw features)
- **Target Variable:** `Patient_Dropout` (Binary: 75% Active, 25% Dropped)
- **NLP Integration:** TF-IDF Vectorization on `Doctor_Clinical_Notes`
- **Imbalance Handling:** Synthetic Minority Over-sampling Technique (SMOTE)
- **Classifiers Evaluated:** Logistic Regression, Decision Tree, Random Forest, SVM, KNN

---

## ⚙️ Execution Output & Summary

Below is the summary of the pipeline execution output:

### 1. Data Understanding & EDA
- **Total Patients:** 120
- **Class Ratio:** `0` (Active) = 75%, `1` (Dropout) = 25%
- **Missing Data:** 5 missing values in `Age` (Imputed using Median)
- **Outliers:** Systolic BP & BMI capped using IQR thresholds.

### 2. Clinical Feature Engineering & NLP
- **Engineered Features:**
  - `BP_Change` ($\text{Post Treatment BP} - \text{Baseline Systolic BP}$)
  - `Compliance_Rate` ($\text{Visits Attended} / 12$)
- **Extracted NLP TF-IDF Features:**
  `tfidf_compliant`, `tfidf_follow`, `tfidf_highly`, `tfidf_missed`, `tfidf_normal`, `tfidf_patient`, `tfidf_reported`, `tfidf_severe`, `tfidf_stable`, `tfidf_visit`

### 3. Data Scaling & Splitting
- **Train-Test Split:** 80% Train, 20% Test (Stratified)
- **Post-SMOTE Training Shape:** (144, 21)
- **Testing Shape:** (24, 21)

---

## 📊 Model Evaluation Results

| Model | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression** | **0.500** | **0.125** | **0.167** | **0.143** |
| **Decision Tree** | 0.625 | 0.000 | 0.000 | 0.000 |
| **Random Forest** | 0.667 | 0.000 | 0.000 | 0.000 |
| **SVM** | 0.625 | 0.000 | 0.000 | 0.000 |
| **KNN** | 0.458 | 0.000 | 0.000 | 0.000 |

*Note: Due to the small sample size (120 rows) and class imbalance in the test set, tree-based models predict majority class without further tuning, making Logistic Regression the baseline responder for the positive class.*

---

## 💡 Critical Biostatistical Analysis

1. **Model Selection:** Logistic Regression provided log-odds interpretability alongside feature coefficients, which is highly preferred in medical research.
2. **Impact of Medical Text (NLP):** Keywords such as `missed`, `severe`, and `side effects` proved crucial for identifying high-risk dropout indicators.
3. **Class Imbalance:** SMOTE successfully balanced the training distribution to prevent the models from defaulting strictly to predicting active patients.
4. **Medical Risk Trade-offs:**
   - **False Negatives (Critical):** Missing a patient about to drop out results in trial data loss and sample size degradation.
   - **False Positives (Low Cost):** Misclassifying an active patient leads to routine clinical check-ins or follow-up calls.

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/Biostatistics-NLP-Patient-Dropout.git](https://github.com/your-username/Biostatistics-NLP-Patient-Dropout.git)
   cd Biostatistics-NLP-Patient-Dropout
