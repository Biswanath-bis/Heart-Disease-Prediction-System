# Heart Attack Prediction using Machine Learning

## Overview

This project predicts the possibility of a heart attack using machine learning classification algorithms.
It is built using a healthcare dataset containing patient medical attributes such as age, cholesterol, blood pressure, chest pain type, and heart rate.
The project compares multiple machine learning models to determine which algorithm performs better for heart disease prediction.

## Problem Statement

Heart disease is one of the leading causes of death worldwide.
Early prediction of heart attack risk can support better diagnosis and treatment decisions.
The goal of this project is to analyze patient health data and build a classification model that predicts whether a person is likely to have heart disease.

## Dataset Features

The dataset contains the following attributes:

* **age** – Age of the patient
* **sex** – Gender of the patient
* **cp** – Chest pain type
* **trestbps** – Resting blood pressure
* **chol** – Cholesterol level
* **fbs** – Fasting blood sugar
* **restecg** – Resting ECG results
* **thalach** – Maximum heart rate achieved
* **exang** – Exercise-induced angina
* **oldpeak** – ST depression induced by exercise
* **slope** – Slope of peak exercise ST segment
* **ca** – Number of major vessels
* **thal** – Thalassemia
* **target** – Heart disease prediction (1 = disease, 0 = no disease)

## Objectives

* Perform data preprocessing and exploratory data analysis
* Train machine learning models on the heart disease dataset
* Compare model performance using classification metrics
* Predict the likelihood of heart disease based on patient health data

## Algorithms Used

This project uses the following machine learning algorithms:

* **Logistic Regression**
* **K-Nearest Neighbors (KNN)**
* **Naive Bayes**

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## Project Workflow

1. **Data Collection**
   Loaded the heart attack prediction dataset.

2. **Data Preprocessing**

   * Checked dataset structure and data types
   * Handled required preprocessing steps
   * Split data into training and testing sets

3. **Exploratory Data Analysis**

   * Analyzed relationships between features
   * Visualized patterns and distributions
   * Observed factors affecting heart disease prediction

4. **Model Training**
   Trained multiple classification models:

   * Logistic Regression
   * KNN
   * Naive Bayes

5. **Model Evaluation**
   Compared model performance using:

   * Accuracy Score
   * Confusion Matrix
   * Precision
   * Recall
   * F1-Score

## Results

The machine learning models were trained and evaluated on the heart disease dataset to predict the possibility of a heart attack.
The project demonstrates how classification algorithms can be used in healthcare data analysis for disease prediction.

## Conclusion

This project shows the application of machine learning in predicting heart disease using patient health data.
By comparing Logistic Regression, KNN, and Naive Bayes, the project provides an understanding of how different classification algorithms perform on a medical dataset.

## Project Files

* `Heart_Attack_Prediction.ipynb` – Jupyter Notebook containing data preprocessing, model training, and evaluation
* `dataset.csv` – Heart disease dataset used in the project
* `README.md` – Project documentation

## How to Run

1. Clone this repository:

```bash
git clone <your-github-repository-link>
```

2. Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Run the notebook file step by step.

## Author

Biswanath Bhuyan
Machine Learning Project
