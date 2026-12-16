# Customer Churn Prediction

A machine learning project that predicts whether a telecom customer is likely to leave a service provider using customer account, service, and billing information.

## Project Overview

Customer churn prediction helps businesses identify customers who may discontinue their services. This project explores customer data, builds classification models, and evaluates their ability to identify potential churners.

## Dataset

- **Dataset:** Telco Customer Churn
- **Original records:** 7,043
- **Records after cleaning:** 7,032
- **Target variable:** `Churn` (Yes/No)
- **Features:** Customer demographics, subscribed services, account details, and billing information.

The dataset CSV is not included in this repository. Download the Telco Customer Churn dataset and place `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the project root directory.

## Workflow

1. Data loading and cleaning
2. Exploratory Data Analysis (EDA)
3. Handling missing values and converting data types
4. Stratified train-test splitting
5. Numerical feature scaling and categorical feature encoding
6. Model training and comparison
7. Cross-validation and held-out test evaluation
8. Feature importance analysis

## Models

The following models were compared:

- Most Frequent Classifier (baseline)
- Logistic Regression
- Random Forest Classifier

Five-fold stratified cross-validation was used for model comparison. Logistic Regression was selected based on its mean cross-validation F1-score.

## Results

### Cross-validation results

| Model | Mean CV F1 | Mean CV PR-AUC |
|---|---:|---:|
| Logistic Regression | 0.632 | 0.659 |
| Random Forest | 0.604 | 0.615 |
| Baseline | 0.000 | 0.266 |

### Held-out test results

| Metric | Score |
|---|---:|
| Accuracy | 72.6% |
| Churn Precision | 49.0% |
| Churn Recall | 79.7% |
| Churn F1-score | 60.7% |
| PR-AUC | 61.8% |
| ROC-AUC | 83.5% |

The selected model identifies approximately 79.7% of actual churners. Its precision of 49.0% indicates that some customers flagged as potential churners do not actually churn.

The model's accuracy is slightly below the majority-class baseline, so accuracy alone does not demonstrate an improvement. Recall and ranking metrics provide additional insight into its ability to identify potential churners.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/riya-bajaj1/customer-churn-prediction.git
cd customer-churn-prediction
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the environment

Windows:

```bash
.venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Download the dataset

Place `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the project root directory.

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Customer_Churn_Prediction.ipynb` and run the cells.

## Future Improvements

- Experiment with decision thresholds to balance precision and recall.
- Perform hyperparameter tuning.
- Explore additional classification algorithms.
- Improve model interpretability and business-focused evaluation.