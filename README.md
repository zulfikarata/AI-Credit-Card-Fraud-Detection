# 💳 AI Credit Card Fraud Detection

This project aims to detect fraudulent credit card transactions with high accuracy using machine learning algorithms. It covers the entire data science pipeline, from data preprocessing to model evaluation.

## 🚀 Project Overview

Credit card fraud detection is a challenging problem due to the extreme class imbalance in the dataset (fraudulent transactions are very rare compared to normal ones). In this study, special techniques are applied to handle this imbalance, and multiple classification models are trained and compared.

## 📊 Dataset Characteristics

The dataset contains credit card transactions made by European cardholders in September 2013.

- **Total Transactions:** 284,807  
- **Fraudulent Transactions:** 492 (0.172%)  
- **Features:** Due to confidentiality, features `V1` to `V28` have been transformed using PCA. `Time` and `Amount` are kept in their original form.

## 🛠️ Steps Applied

### 1. Exploratory Data Analysis (EDA)
- Checking for missing values in the dataset.
- Visualizing the class distribution of fraudulent and non-fraudulent transactions.
- Analyzing transaction amounts and time-based distributions.

### 2. Data Preprocessing
- Scaling the `Amount` and `Time` features using **Standard Scaling**.
- Splitting the dataset into training and testing sets.

### 3. Handling Imbalanced Data
- Techniques such as **Sub-Sampling** or **SMOTE** are applied to balance the classes so that the model can better learn fraud patterns.

### 4. Model Training and Algorithms
The following models are trained and their performances are compared:
- **Logistic Regression**
- **K-Nearest Neighbors (KNN)**
- **Support Vector Classifier (SVC)**
- **Decision Tree Classifier**

### 5. Performance Evaluation
Model performance is evaluated not only using **Accuracy**, but also with the following metrics:
- **Confusion Matrix**
- **Precision & Recall**
- **F1-Score**
- **ROC-AUC Score**

## 📈 Findings and Results

- The model achieved a high **Recall** score in detecting fraudulent transactions.  
- As in real-world scenarios, the primary objective was to minimize **false negatives** (fraudulent transactions incorrectly classified as normal).

## 📦 Requirements

To run this project, the following libraries must be installed:

- Python 3.x  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

## 💻 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/zulfikarata/AI-Credit-Card-Fraud-Detection.git
