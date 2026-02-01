# Machine Learning for Acute Kidney Injury (AKI)

This project explores machine learning approaches for predicting acute kidney injury (AKI) in ICU patients using electronic health record data.

---

## Overview

The project focuses on early AKI risk prediction and follows a standard clinical machine learning workflow, including data preprocessing, exploratory analysis, and model evaluation.

It is developed as a personal research and portfolio project.

---

## Project Structure

The repository contains two main notebooks:

- **EDA_and_Preprocessing.ipynb**  
  Data cleaning, cohort construction, feature engineering, and exploratory analysis.

- **Modeling.ipynb**  
  Model training and evaluation using multiple machine learning models.

---

## Methods

Several baseline and advanced machine learning models are explored and compared using standard classification metrics.

Details of feature selection, modeling choices, and evaluation results are documented in the notebooks.

---

## Data Source

The analysis is based on ICU electronic health record data derived from **MIMIC-IV**.

Due to data access restrictions, processed datasets are not included in this repository.  
The notebooks assume the data are available locally (e.g. when running in Google Colab).

---

## Tech Stack

- Python  
- pandas, numpy  
- scikit-learn, LightGBM, PyTorch  
- matplotlib, seaborn  
