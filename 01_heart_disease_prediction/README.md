# Heart Disease Prediction Using Machine Learning

## Project Overview

This project focuses on predicting the presence of heart disease using Machine Learning classification techniques.
The project uses the Heart Disease UCI dataset, which contains medical information about patients, such as age, blood pressure, cholesterol level, chest pain type and maximum heart rate.
The main objective is to develop a classification model that analyzes these medical attributes and predicts whether a person has heart disease.

## Problem Statement

Heart disease is a major health concern. Identifying potential risk indicators is important for supporting healthcare research and early risk assessment.
This project uses historical patient data to build a Machine Learning classification model that predicts the presence or absence of heart disease based on the available medical attributes.
**Note:** This is an educational Machine Learning project and is not intended for medical diagnosis.

## Dataset Information

**Dataset Name:** Heart Disease UCI

**Dataset Source:** [Kaggle – Heart Disease UCI](https://www.kaggle.com/datasets/mragpavank/heart-diseaseuci)

**Dataset File:** `heart.csv` (confirm the downloaded filename)

**Target Variable:** `target`

The dataset contains medical attributes related to patients and their heart health.

### Dataset Features

| Feature | Description |
|---|---|
| `age` | Age of the patient |
| `sex` | Gender of the patient |
| `cp` | Chest pain type |
| `trestbps` | Resting blood pressure |
| `chol` | Serum cholesterol level |
| `fbs` | Fasting blood sugar |
| `restecg` | Resting electrocardiographic results |
| `thalach` | Maximum heart rate achieved |
| `exang` | Exercise-induced angina |
| `oldpeak` | ST depression induced by exercise |
| `slope` | Slope of the peak exercise ST segment |
| `ca` | Number of major vessels |
| `thal` | Thalassemia-related category |
| `target` | Heart disease classification (Target Variable) |

## Technologies and Libraries

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Git and GitHub

## Project Workflow

### 1. Dataset Loading and Understanding

- Import the required Python libraries.
- Load the Heart Disease dataset.
- Explore dataset dimensions and data types.
- Understand the input features and target variable.

### 2. Exploratory Data Analysis (EDA)

EDA is performed to understand the dataset and identify patterns in patient medical information.

- Analyze numerical and categorical features.
- Explore statistical information.
- Check the distribution of the target variable.
- Analyze relationships between medical features.
- Visualize important patterns using charts.

### 3. Data Preprocessing

Prepare the dataset for Machine Learning.

- Separate independent features (X) and dependent target (Y).
- Check data quality and missing values.
- Prepare the input features for model training.
- Split the dataset into training and testing sets.

### 4. Model Building

**Logistic Regression**

Logistic Regression is a supervised Machine Learning classification algorithm used to predict categorical outcomes.

In this project, it is used to classify whether a patient has heart disease based on the provided medical attributes.

### 5. Model Evaluation

Evaluate the trained model using accuracy score.

- Training Accuracy: Measures performance on training data.
- Testing Accuracy: Measures performance on unseen testing data.

### 6. Predictive System

Build a simple predictive system that accepts patient medical information and uses the trained Logistic Regression model to predict the output class.


## Learning Outcomes

Through this project, I aim to understand:

- Practical implementation of classification algorithms.
- Working with healthcare-related datasets.
- Exploratory Data Analysis.
- Understanding independent and dependent variables.
- Train-test splitting.
- Logistic Regression implementation.
- Model training and prediction.
- Classification model evaluation.
- Building a simple predictive system.
- Managing projects using Git and GitHub.

## Learning Reference

This project is developed as a hands-on learning exercise with reference to the following tutorial:

[Heart Disease Prediction using Machine Learning with Python – Siddhardhan](https://www.youtube.com/watch?v=qmqCYC-MBQo)
