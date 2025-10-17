# DA5401 Assignment 6: Imputation via Regression for Missing Data

## Student Information

- **Name:** Saggurthi Dinesh  
- **Roll Number:** BE21B032  
- **Email:** [be21b032@smail.iitm.ac.in](mailto:be21b032@smail.iitm.ac.in)  
- **Course:** DA5401 - Data Analytics Laboratory  
- **Assignment:** Assignment 6  

---

## Project Structure

DA5401/A6/
├── DA5401_BE21B032_A6.ipynb # Main Jupyter Notebook
└── README.md # This file


---

## Requirements

- Python 3.8+  
- Required packages:

  ```bash
  pandas
  numpy
  matplotlib
  seaborn
  scikit-learn

Dataset

Source: UCI Credit Card Default Clients Dataset

Target Variable: default.payment.next.month

Columns with Artificial Missing Values:

AGE

LIMIT_BAL

BILL_AMT1

Missing values were artificially introduced (5–10%) under the Missing At Random (MAR) assumption to simulate real-world data challenges.

Implementation Details
Objective

To compare multiple imputation strategies for handling missing values in a credit risk dataset and evaluate their downstream impact on classification performance.

Part A: Data Preprocessing and Imputation [20 points]
1. Data Preparation

Loaded the dataset and introduced 7% MAR missing values in selected numeric columns.

Verified missingness distribution and column correlations.

2. Imputation Strategy 1: Median Imputation (Baseline)

Filled missing values with column medians.

Explained why the median is preferred over the mean for skewed financial data.

3. Imputation Strategy 2: Linear Regression Imputation

Chose AGE as the imputed column.

Used Linear Regression trained on non-missing rows to predict missing values.

Verified R² and RMSE on a validation split to evaluate regression accuracy.

4. Imputation Strategy 3: Non-Linear Regression Imputation (KNN)

Applied K-Nearest Neighbors Regressor on the same AGE column.

Compared diagnostic metrics (R², RMSE) with the linear model to assess non-linearity effects.

Part B: Model Training and Performance Assessment [10 points]
1. Data Splitting

Created four datasets:
A: Median Imputed,
B: Linear Regression Imputed,
C: KNN Regression Imputed,
D: Listwise Deletion (rows with NaNs removed).

Performed stratified train-test split (70:30) to preserve class distribution.

2. Standardization

Applied StandardScaler fitted only on the training set for each dataset to prevent data leakage.

3. Model Training

Trained Logistic Regression classifiers on all four datasets.

Evaluated performance using Accuracy, Precision, Recall, and F1-score.

Conclusion

This assignment demonstrates how different imputation strategies can impact predictive performance in financial classification tasks.
While simple median imputation is computationally efficient, regression-based imputations, especially non-linear ones, better preserve data integrity and improve downstream learning outcomes.
