# Loan-Default-Prediction-Using-Machine-Learning
A KNIME-based machine learning project comparing five classification algorithms to predict loan defaults using 35,000 loan applications.
Loan Default Prediction Using Machine Learning
Project Overview

This project investigates the application of supervised machine learning techniques to predict loan defaults using financial and demographic information from 35,000 loan applications.

Developed using KNIME Analytics Platform as part of an undergraduate data analytics assessment at the University of Technology Sydney, the project compares five classification algorithms and evaluates how different preprocessing strategies influence predictive performance.

The analysis focuses on identifying potentially high-risk loan applicants and examining the effectiveness of machine learning techniques for credit risk assessment.

Project Objectives

The project aimed to:

Develop machine learning models that classify loan default outcomes.
Investigate the effects of missing-value handling and class imbalance.
Compare the predictive performance of five classification algorithms.
Evaluate models using accuracy, precision, recall and Cohen's Kappa.
Assess predictive performance through Kaggle submissions.
Identify a suitable model for further credit-risk analysis.
Dataset

The dataset contained approximately 35,000 loan applications, with variables describing applicant characteristics and financial circumstances.

Examples include:

Applicant age
Annual income
Credit score
Loan amount
Debt-to-income ratio
Employment status
Account balance
Loan duration

The target variable was binary:

0: No loan default
1: Loan default
Technologies Used

Primary software: KNIME Analytics Platform

Techniques:

Data preprocessing
Missing-value imputation
Categorical encoding
Min-Max normalisation
Class balancing
Supervised machine learning
Predictive model evaluation

External evaluation: Kaggle

Machine Learning Models

Five classification algorithms were implemented and compared.

Model	Best reported accuracy
Random Forest	83.92%
Decision Tree	82.58%
K-Nearest Neighbours	72.11%
Neural Network	64.86%
Support Vector Machine	61.33%
Experimental Design

Four preprocessing configurations were investigated for each classifier.

Version	Missing-value strategy	Class distribution
V1	Remove incomplete rows	Unbalanced
V2	Median/Mode imputation	Unbalanced
V3	Remove incomplete rows	Balanced
V4	Median/Mode imputation	Balanced

The investigation examined how preprocessing choices affected model performance.

Key Findings

Random Forest achieved the strongest overall reported performance.

Highest internal accuracy: 83.924% (V1).
Highest reported Cohen's Kappa: 0.645 (V2 and V3).
Highest reported Kaggle F1 score: 0.786.

Random Forest V2 was selected as the preferred configuration in the original report because it performed well across multiple evaluation metrics.

Decision Tree also demonstrated competitive classification performance.

In contrast, the Support Vector Machine models struggled to identify loan defaults, producing a reported Cohen's Kappa of zero.

Limitations

The project identified several challenges:

Missing data affected dataset retention.
Class imbalance influenced model evaluation.
Some algorithms required additional preprocessing.
Certain models experienced technical and computational difficulties.
The original preprocessing and evaluation pipeline requires further validation to rule out potential data leakage.

The results should therefore be interpreted as exploratory academic findings rather than evidence of a production-ready credit-risk model.
