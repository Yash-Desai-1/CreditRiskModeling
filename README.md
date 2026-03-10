
# Credit Risk Modeling

## Overview
A Python project for analyzing and predicting credit risk using machine learning techniques. This project implements models to assess the probability of default and classify borrowers by credit risk level.

## Features
- **Data Analysis**: Exploratory data analysis (EDA) of credit datasets
- **Feature Engineering**: Preprocessing and transformation of financial features
- **Model Development**: Implementation of classification algorithms (Logistic Regression, Random Forest, Gradient Boosting)
- **Risk Assessment**: Probability of default (PD) calculation and risk scoring
- **Model Evaluation**: Cross-validation, performance metrics, and ROC analysis

## Technologies
- **Python 3.x**
- **Libraries**: pandas, scikit-learn, numpy, matplotlib, seaborn
- **Machine Learning**: Classification models and statistical analysis

## Project Structure

```
CreditRiskModeling/
│
├── analysis_model.ipynb          # Jupyter notebook for data analysis and model training
├── app.py                        # Python application for running the credit risk model
│
├── german_credit_data.csv       # Dataset used for training and testing
│
├── extra_trees_credit_model.pkl # Trained ExtraTrees machine learning model
├── Checking_account_encoder.pkl # Encoder for checking account feature
├── Saving_accounts_encoder.pkl  # Encoder for saving accounts feature
├── Housing_encoder.pkl          # Encoder for housing feature
├── Sex_encoder.pkl              # Encoder for gender feature
├── target_encoder.pkl           # Encoder for target labels
│
├── requirements.txt             # Python dependencies
└── README.md                    # Project documentation
```

## Getting Started
1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Explore notebooks for detailed analysis
4. Train models using scripts in `src/`

## License
[Add your license here]

## Detailed Project Description

This credit risk modeling system provides a comprehensive framework for financial institutions to evaluate borrower creditworthiness. The project processes historical loan data to identify patterns and risk factors that influence default probability.

### Key Components

**Data Pipeline**: Accepts raw credit datasets and performs automated cleaning, missing value imputation, and outlier detection.

**Feature Engineering**: Creates derived metrics such as debt-to-income ratios, payment history scores, and behavioral indicators that improve model predictive power.

**Model Ensemble**: Combines multiple algorithms to leverage strengths of logistic regression (interpretability), random forest (non-linear relationships), and gradient boosting (accuracy).

### Use Cases
- Loan approval decision support
- Portfolio risk assessment
- Pricing models based on credit tier
- Regulatory compliance reporting (PD estimation for capital requirements)

## How to Run
streamlit run app.py

## Web Application Demo
 ![alt text](image.png)