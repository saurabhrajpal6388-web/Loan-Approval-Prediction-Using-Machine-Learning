# Loan Approval Prediction

A machine learning project that predicts whether a loan application is likely to be **approved (Y)** or **rejected (N)** using applicant and loan information.

## Project Overview

This project uses the `LoanApprovalPrediction.csv` dataset and follows these steps:

1. Load and inspect the dataset.
2. Clean the data (drop `Loan_ID`, normalize the `Dependents` column, and inspect duplicates and missing values).
3. Explore the data with visualizations.
4. Separate the input features from the `Loan_Status` target.
5. Impute missing numerical and categorical values, scale numerical features, and one-hot encode categorical features.
6. Split the data into training and testing sets (80/20, stratified, `random_state=42`).
7. Train and compare Logistic Regression and Random Forest classifiers.
8. Evaluate the best model and save the fitted pipeline.

## Files and Folder Structure

```text
Loan-Approval-Prediction/
├── LoanApprovalPrediction.csv   # Dataset (598 rows, 13 columns)
├── loan_prediction.ipynb        # Complete analysis and model-training notebook
├── loan_approval_model.pkl      # Serialized fitted scikit-learn pipeline
├── requirements.txt             # Python dependencies
├── .gitignore                   # Files excluded from Git
└── README.md                    # Project documentation
```

## Requirements

- Python 3.10+
- Jupyter Notebook
- Packages listed in `requirements.txt`

## Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/Loan-Approval-Prediction.git
   cd Loan-Approval-Prediction
   ```

2. Create and activate a virtual environment (recommended):

   ```bash
   python -m venv .venv
   ```

   Windows:

   ```bash
   .venv\Scripts\activate
   ```

   macOS/Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Launch Jupyter and open the notebook:

   ```bash
   jupyter notebook
   ```

   Run the cells in `loan_prediction.ipynb` from top to bottom. Keep the CSV file in the repository root so the notebook's relative path works.

## Model Input Features

The model uses the following columns:

- `Gender`
- `Married`
- `Dependents`
- `Education`
- `Self_Employed`
- `ApplicantIncome`
- `CoapplicantIncome`
- `LoanAmount`
- `Loan_Amount_Term`
- `Credit_History`
- `Property_Area`

The target column is `Loan_Status` (`Y` = approved, `N` = rejected). `Loan_ID` is removed during preprocessing.

## Important Note About the Saved Model

The supplied `loan_approval_model.pkl` was serialized with scikit-learn **1.9.1**. Load it with the same scikit-learn version for best compatibility. Pickle/joblib model files should only be loaded from trusted sources. If compatibility problems occur, rerun the notebook to retrain and save the model in your environment.

## Disclaimer

This is an educational machine learning project, not a real-world lending or financial decision system. Predictions should not be used as the sole basis for approving or rejecting a loan.
