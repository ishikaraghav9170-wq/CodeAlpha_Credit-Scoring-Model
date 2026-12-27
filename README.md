# Credit Scoring Prediction using Machine Learning

## Project Overview
This project predicts whether a customer is creditworthy or not based on their financial and credit-related information using Machine Learning classification algorithms.

## Problem Statement
Financial institutions need to evaluate a customer's creditworthiness before approving loans. This project uses machine learning models to classify customers based on their financial and credit history.

## Features Used
- Annual Income
- Loan Amount
- Loan Duration
- Credit History
- Missed Payments
- Existing Loans
- Employment Years
- Savings
- Loan Purpose

## Data Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Outlier Detection and Handling
- Categorical Encoding
- Standard Scaling
- Train-Test Split

## Machine Learning Algorithms
1. Logistic Regression
2. Decision Tree
3. Random Forest

## Model Selection
Random Forest Classifier was selected as the final model after comparing the performance of all three algorithms.

## Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open Project Folder

```bash
cd Credit-Scoring-Prediction
```

### Step 3: Create Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 6: Run the Notebook

1. Open `model.ipynb'
2. Make sure the dataset path is correct.
3. Select the Python kernel.
4. Run all cells from top to bottom.
5. View model training, evaluation metrics and predictions for new customer data.

