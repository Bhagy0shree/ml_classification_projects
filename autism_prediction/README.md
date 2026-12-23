# Autism Prediction using Machine Learning

## Project Overview

This project focuses on predicting Autism Spectrum Disorder (ASD) using Machine Learning classification techniques.
The project involves analysing the dataset, performing Exploratory Data Analysis (EDA), preprocessing the data, and building a classification model.

**Note:** This is an educational machine learning project. Its predictions are not a clinical diagnosis.

## Problem Statement

The objective is to build a machine learning classification model using screening scores and demographic features to predict the target class.

## Dataset

- **Dataset Name:** Autism Prediction Dataset
- **Source:** [Kaggle – Autism Prediction Dataset](https://www.kaggle.com/datasets/shivamshinde123/autismprediction)
- **Dataset File:** `train.csv`
- **Problem Type:** Binary Classification
- **Total Columns:** 21
- **Input Features:** 20
- **Target Column:** `Class/ASD`

## Dataset Features

| Column | Description |
|---|---|
| `ID` | Unique record identifier |
| `A1_Score` – `A10_Score` | Scores from 10 autism screening questions |
| `age` | Age of the individual |
| `gender` | Gender of the individual |
| `ethnicity` | Ethnic background |
| `jaundice` | History of jaundice at birth |
| `austim` | Family history of autism |
| `contry_of_res` | Country of residence |
| `used_app_before` | Whether the screening application was used before |
| `result` | Overall screening result score |
| `age_desc` | Age description |
| `relation` | Relationship of the person completing the screening |
| `Class/ASD` | Target column indicating the ASD classification |

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

### 1. Data Loading and Inspection

- Import the required Python libraries.
- Load the dataset using Pandas.
- Inspect dataset shape, columns and data types.
- Check statistical information.

### 2. Exploratory Data Analysis (EDA)

The following insights were observed:

- A few outliers were found in numerical columns such as `age` and `result`.
- Class imbalance was observed in the target column.
- Class imbalance was also observed in categorical features.
- No highly correlated columns were identified.

### 3. Data Preprocessing

- Performed Label Encoding on categorical features.
- Saved the encoders for reuse.

### 4. Model Building

- To be updated after completing the model-building steps.
- Classification algorithms will be documented based on the actual implementation.

### 5. Model Evaluation

- Evaluation metrics will be added after completing the model.
- Actual model performance results will be documented.

## Learning Outcomes

- Understanding EDA for classification problems.
- Identifying outliers and class imbalance.
- Understanding numerical and categorical features.
- Performing Label Encoding.
- Saving and reusing encoders.
- Building a machine learning classification project.

## Learning Reference

- **YouTube Tutorial:** [Autism Prediction Using Machine Learning – Siddhardhan](https://www.youtube.com/watch?v=xwaUuAR-W1A)
