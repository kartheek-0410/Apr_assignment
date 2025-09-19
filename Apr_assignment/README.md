# Customer Churn Prediction using Logistic Regression

This project demonstrates how to build and evaluate a Logistic Regression model to predict whether a customer will churn (cancel their service) based on their demographic, service usage, and contract details.

## Project Overview

The primary goal is to preprocess a dataset of customer information, including demographics and service usage. A Logistic Regression model is then trained to predict customer churn. The final model is evaluated on a held-out test set to measure its real-world performance, using key metrics to understand its effectiveness.

## Dataset

- **Source**: Telco Customer Churn
- **Description**: The dataset contains various attributes of telecommunications customers, including gender, tenure, MonthlyCharges, Contract, and TotalCharges. The final column, Churn, indicates whether a customer has churned.
- **Target Variable**: Churn (Yes/No)
- **Size**: The dataset is small, containing approximately 7,000 customer records, making it ideal for a quick demonstration.

## Methodology

The project follows a standard machine learning workflow:

### Data Preprocessing

1. **Loading Data**: The dataset is loaded from a CSV file.

2. **Handling Missing Values**: The TotalCharges column, which contains some missing values (represented by spaces), is converted to a numeric type, and the rows with missing data are removed.

3. **Feature and Target Separation**: The Churn column is separated as the target variable (y), and all other columns are used as features (X). The Churn values ('Yes' and 'No') are converted to 1s and 0s.

4. **Data Transformation**: A ColumnTransformer is used to apply different preprocessing steps to different types of features:
   - **Numerical Features** (tenure, MonthlyCharges): These are scaled using StandardScaler to have a mean of 0 and a standard deviation of 1.
   - **Categorical Features** (gender, Contract, etc.): These are converted into numerical format using OneHotEncoder.

### Model Training

1. **Data Splitting**: The preprocessed dataset is split into a training set (80%) and a test set (20%) to ensure an unbiased evaluation. The training set is used to fit the Logistic Regression model.

2. **Pipeline**: A Pipeline is created to chain the preprocessing steps and the Logistic Regression model together, ensuring a clean and reproducible workflow.

### Model Evaluation

The final model is evaluated on the unseen test set using the following metrics:

- **Accuracy**: The overall percentage of correct predictions
- **Precision**: The proportion of positive predictions that were actually correct
- **Recall**: The proportion of actual positive cases that were correctly identified
- **F1-Score**: The harmonic mean of Precision and Recall
- **Confusion Matrix**: A table showing the performance of the classification model, including true positives, true negatives, false positives, and false negatives

## Results

The final model's performance on the unseen test set is as follows:

### Model Performance on Test Set:
```
Accuracy:  0.80
Precision: 0.65
Recall:    0.57
F1-Score:  0.61
```

### Confusion Matrix:
```
[[917 116]
 [160 214]]
```

- **True Negatives (917)**: The model correctly predicted 917 customers would not churn.
- **False Positives (116)**: The model incorrectly predicted 116 customers would churn when they actually did not.
- **False Negatives (160)**: The model incorrectly predicted 160 customers would not churn when they actually did.
- **True Positives (214)**: The model correctly predicted 214 customers would churn.

The model demonstrates a respectable accuracy of 80%, indicating it correctly predicts the outcome for most customers. The precision of 0.65 means that when the model predicts a customer will churn, it is correct about 65% of the time. The recall of 0.57 shows that the model is able to identify 57% of all customers who actually churn.