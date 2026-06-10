# Indian Liver Disease Prediction using Machine Learning

## 📌 Project Overview

This project focuses on predicting liver disease in Indian patients using Machine Learning techniques. The workflow includes data cleaning, exploratory data analysis (EDA), feature engineering, clustering, classification, and model evaluation.

The goal is to identify patterns in patient health records and build a predictive model capable of determining whether a patient is likely to have liver disease.

---

## 📊 Dataset Information

**Dataset:** Indian Liver Patient Dataset (ILPD)

The dataset contains demographic and medical information such as:

* Age
* Gender
* Total Bilirubin
* Direct Bilirubin
* Alkaline Phosphotase (Alkphos)
* Alamine Aminotransferase (SGPT)
* Aspartate Aminotransferase (SGOT)
* Total Proteins
* Albumin
* Albumin and Globulin Ratio
* Liver Disease Status

---

## 🎯 Project Objectives

* Clean and preprocess healthcare data
* Perform exploratory data analysis
* Identify important liver-related biomarkers
* Apply clustering techniques for patient segmentation
* Build predictive machine learning models
* Evaluate model performance using multiple metrics

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Joblib
* Jupyter Notebook / Google Colab
* Git & GitHub

---

## 🔄 Project Workflow

```text
Data Collection
        ↓
Data Cleaning
        ↓
Missing Value Treatment
        ↓
Exploratory Data Analysis
        ↓
Feature Engineering
        ↓
Feature Scaling
        ↓
K-Means Clustering
        ↓
Random Forest Classification
        ↓
Model Evaluation
        ↓
Result Interpretation
```

---

## 📈 Exploratory Data Analysis

The project includes various visualizations such as:

* Missing Value Heatmap
* Age Distribution
* Gender Distribution
* Correlation Heatmap
* Feature Distributions
* Boxplots for Outlier Detection
* Scatter Plots
* Pair Plots

---

## 🤖 Machine Learning Models

### K-Means Clustering

Used for patient segmentation and identifying hidden patterns within the dataset.

### Random Forest Classifier

Used to predict whether a patient is suffering from liver disease based on clinical attributes.

---

## 📏 Evaluation Metrics

The model is evaluated using:

* Accuracy Score
* Precision
* Recall
* F1 Score
* Confusion Matrix

---

## 📂 Project Structure

```text
Indian-Liver-Disease-Prediction/
│
├── data/
│   └── Indian_Liver_Patient.csv
│
├── notebook/
│   └── Liver_Prediction.ipynb
│
├── images/
│   ├── correlation_heatmap.png
│   ├── confusion_matrix.png
│   ├── age_distribution.png
│   └── feature_importance.png
│
├── models/
│   └── random_forest.pkl
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🚀 How to Run the Project

### Clone Repository

```bash
git clone https://github.com/aryanmotghare293/Indian-Liver-Disease-Prediction.git
```

### Navigate to Project

```bash
cd Indian-Liver-Disease-Prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Notebook

Open:

```text
notebook/Liver_Prediction.ipynb
```

using Jupyter Notebook, VS Code, or Google Colab.

---

## 📊 Results

The Random Forest model was trained on the processed dataset and evaluated using standard classification metrics.

Key outcomes include:

* Effective liver disease prediction
* Identification of influential clinical features
* Visualization-driven insights from patient data

---

## 🔮 Future Improvements

* Hyperparameter Tuning
* XGBoost Implementation
* Support Vector Machines (SVM)
* PCA for Dimensionality Reduction
* SHAP Explainability
* Streamlit Web Application Deployment
* Healthcare Dashboard Development

---

## 👨‍💻 Author

**Aryan Motghare**

Aspiring Data Analyst & Machine Learning Enthusiast

GitHub: https://github.com/aryanmotghare293

---

## ⭐ If you found this project useful, please consider giving it a star.
