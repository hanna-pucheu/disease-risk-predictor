# Disease Risk Prediction Pipeline

An end-to-end machine learning pipeline designed to predict disease risk using large-scale healthcare data containing lifestyle and physiological indicators.

## Project Overview

This project analyzes over 100,000 healthcare records to identify patterns associated with disease risk and build predictive machine learning models capable of classifying high-risk individuals.

A major focus of the project was addressing severe class imbalance in the dataset to improve prediction performance on minority disease cases.

## Objectives

- Predict disease risk using healthcare and lifestyle features
- Build and evaluate machine learning classification models
- Address class imbalance using resampling techniques
- Improve minority-class recall and model robustness

## Dataset

The dataset contains 100k+ healthcare records with features such as:
- Physiological indicators
- Lifestyle factors
- Demographic information
- Health-related metrics

## Methods

### Data Preprocessing
- Missing value handling
- Feature encoding
- Data normalization/scaling
- Train-test splitting

### Imbalance Handling
Implemented resampling techniques to address severe class imbalance and improve prediction performance on minority disease classes.

### Machine Learning Models
Models evaluated may include:
- Logistic Regression
- Random Forest
- XGBoost
- Other classification algorithms

## Tools & Libraries

- Python
- pandas
- NumPy
- scikit-learn
- matplotlib
- seaborn
- Jupyter Notebook

## Results

- Improved minority-class recall from approximately **0.00 to ~0.50**
- Increased model sensitivity to underrepresented disease cases
- Developed a scalable and reproducible ML pipeline for healthcare prediction tasks
