# 🩺 Task 3: Breast Cancer Detection

## 📘 Overview
This project focuses on building a **binary classification model** that predicts whether a breast tumor is **malignant** or **benign** based on real clinical features.  
Using machine learning algorithms such as **Support Vector Machine (SVM)** and **Random Forest**, the model analyzes numerical attributes derived from breast cancer diagnostic data to assist in early and reliable cancer detection.

---

## 🎯 Objective
- To preprocess and analyze the breast cancer dataset.  
- To train and evaluate a machine learning model (SVM / Random Forest).  
- To assess performance using **Precision**, **Recall**, **F1-score**, and **ROC-AUC curve**.  

---

## 🧰 Tools & Libraries Used
- **Python** – Core programming language  
- **Pandas** – Data manipulation and analysis  
- **Seaborn** – Statistical data visualization  
- **Matplotlib** – Graph and chart plotting  
- **Scikit-learn (sklearn)** – Machine learning model building and evaluation  

---

## 📊 Dataset
- **Name:** Breast Cancer Wisconsin (Diagnostic) Dataset  
- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic)) or directly available in Scikit-learn  
- **Samples:** 569  
- **Features:** 30 numerical attributes (e.g., radius, texture, smoothness, etc.)  
- **Target:**  
  - `Malignant` (cancerous)  
  - `Benign` (non-cancerous)  

You can load it directly using:
```python
from sklearn.datasets import load_breast_cancer
