
#  Credit Card Fraud Detection using Machine Learning

## Project Overview

This project aims to detect fraudulent credit card transactions using a Machine Learning model. The dataset is highly imbalanced, making fraud detection a challenging task.



##  Dataset Details

* Dataset contains anonymized features (V1 to V28) obtained using PCA
* Additional features:

  * `Time`
  * `Amount`
* Target variable:

  * `0` → Legitimate Transaction
  * `1` → Fraudulent Transaction

## Problem Statement

Fraudulent transactions are extremely rare compared to legitimate ones, leading to a **class imbalance problem**, which can reduce model performance.



##  Steps Performed

### 1. Data Collection & Loading

* Loaded dataset using Pandas
* Explored dataset using:

  * `.head()`, `.tail()`, `.info()`

### 2. Data Analysis

* Checked for missing values
* Analyzed distribution of fraud vs legit transactions

### 3. Handling Imbalanced Data

* Applied **Under-Sampling**
* Created a balanced dataset:

  * Equal number of fraud and legit transactions

### 4. Feature & Target Separation

* Independent variables → Features
* Dependent variable → Class

### 5. Model Training

* Used **Logistic Regression**
* Trained model on balanced dataset

### 6. Model Evaluation

* Evaluated accuracy on:

  * Training data
  * Testing data



##  Results

* Model achieved good accuracy on both training and test data
* Demonstrates effective classification despite imbalance



##  Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn



## Files

* `Credit Card Fraud Detection.ipynb` → Main notebook


