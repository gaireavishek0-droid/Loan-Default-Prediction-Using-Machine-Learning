A KNIME-based machine learning project comparing five classification algorithms for predicting loan defaults using a dataset of 35,000 loan applications.
# Loan Default Prediction Using Machine Learning

### Applied Data Science | Predictive Analytics | KNIME

A supervised machine learning project comparing five classification algorithms to predict loan defaults using 35,000 loan applications.

**Technologies:** KNIME Analytics Platform | Machine Learning | Predictive Analytics | Kaggle

---

## 1. Project Overview

This project applies supervised machine learning to predict loan defaults using financial and demographic information from 35,000 loan applications as the dataset are generated dataset.

Developed in KNIME Analytics Platform as part of an undergraduate data analytics assessment at the University of Technology Sydney (UTS), the project evaluates five classification algorithms and examines how different data preprocessing strategies affect predictive performance.

The primary objective was to identify potentially high-risk loan applicants and assess which machine learning approaches are best suited for credit risk analysis.

The project also incorporated Kaggle competition submissions to evaluate model predictions against an external dataset.

---

## 2. Business Problem

Financial institutions face significant financial risks when borrowers fail to repay their loans.

Accurately identifying applicants with a higher probability of default can support:

- Credit risk assessment
- Lending decisions
- Financial risk management
- Reduction of potential loan losses
- Data-driven decision-making

A key challenge is identifying borrowers who may default while minimising misclassifying creditworthy applicants.

This project investigates whether supervised machine learning algorithms can identify patterns associated with loan default risk.

---

## 3. Project Objectives

The project aimed to:

1. Develop machine learning models capable of classifying loan default outcomes.
2. Investigate the effects of missing-value handling and class imbalance.
3. Compare five supervised machine learning algorithms.
4. Evaluate predictive performance using accuracy, precision, recall and Cohen's Kappa.
5. Assess model predictions through Kaggle competition submissions.
6. Identify a suitable classification model for further credit risk analysis.

---

## 4. Dataset Description

The dataset contains approximately **35,000 loan applications**, including financial, demographic, and employment-related characteristics.

### Example Features

| Feature | Description |
|---------|-------------|
| Age | Applicant's age |
| Income | Annual income |
| Credit Score | Creditworthiness indicator |
| Loan Amount | Requested loan amount |
| Debt-to-Income Ratio | Debt relative to income |
| Employment Status | Applicant's employment category |
| Account Balance | Available account balance |
| Loan Duration | Loan repayment period |

### Target Variable

The prediction target was `loan_default`, a binary classification variable:

- **0:** No loan default
- **1:** Loan default

### Class Distribution

The original dataset contained:

- **61.3%:** Non-default cases
- **38.7%:** Default cases

This imbalance was investigated because classification algorithms may favour the majority class.

---

## 5. Technologies and Methods

### Software

- KNIME Analytics Platform
- Kaggle

### Data Preparation

- Missing-value handling
- Median and mode imputation
- Categorical feature encoding
- Min-Max normalisation
- Class balancing
- Feature selection
- Stratified train/test partitioning

### Machine Learning

- Decision Tree
- Random Forest
- K-Nearest Neighbours
- Support Vector Machine
- Neural Network (Multilayer Perceptron)

### Evaluation Metrics

- Classification accuracy
- Precision
- Recall
- Cohen's Kappa
- Confusion matrices
- ROC analysis
- Kaggle F1 score

---

## 6. Experimental Design

Four preprocessing configurations were investigated for each classification algorithm.

| Version | Missing-Value Strategy | Class Distribution |
|---------|------------------------|-------------------|
| V1 | Remove incomplete rows | Unbalanced |
| V2 | Median/Mode imputation | Unbalanced |
| V3 | Remove incomplete rows | Balanced |
| V4 | Median/Mode imputation | Balanced |

The purpose was to investigate whether different preprocessing strategies improved classification performance.

A stratified 70/30 training and testing partition was used in the original workflow.

The balanced configurations used equal-size sampling.

---

## 7. Machine Learning Models

Five supervised classification algorithms were implemented and compared.

### Decision Tree

A rule-based classification algorithm that generates interpretable decision boundaries.

### Random Forest

An ensemble learning algorithm combining multiple decision trees to improve predictive performance.

### K-Nearest Neighbours

An instance-based classification algorithm that predicts outcomes using neighbouring observations.

### Support Vector Machine

A classification algorithm that attempts to identify a separating decision boundary between classes.

### Neural Network

A Multilayer Perceptron trained using resilient backpropagation to investigate nonlinear relationships between applicant characteristics.

---

## 8. Internal Model Evaluation

The following table summarises the highest reported classification accuracy for each algorithm.

| Machine Learning Model | Best Reported Accuracy |
|------------------------|------------------------|
| Random Forest | 83.92% |
| Decision Tree | 82.58% |
| K-Nearest Neighbours | 72.11% |
| Neural Network | 64.86% |
| Support Vector Machine | 61.33% |

### Key Observations

**Random Forest achieved the highest reported internal classification accuracy.**

Decision Tree also demonstrated competitive performance.

K-Nearest Neighbours achieved moderate classification accuracy.

Neural Network and Support Vector Machine produced weaker results under the configurations investigated.

The Support Vector Machine models recorded a Cohen's Kappa of zero, indicating that their predictions provided no agreement beyond chance under the reported evaluation.

---

## 9. Kaggle Competition Evaluation

In addition to internal model evaluation, predictions were submitted to a Kaggle competition.

This provided an external assessment of predictive performance on competition data.

The original assessment report documented the following Kaggle F1 scores.

### Kaggle Results

| Model | Reported Kaggle F1 Score | Ranking |
|-------|--------------------------|---------|
| Random Forest | 0.786 | 1st |
| Decision Tree | 0.765 | 2nd |
| K-Nearest Neighbours | 0.602 | 3rd |
| Neural Network | 0.450 | 4th |
| Support Vector Machine | 0.000 | 5th |

### Interpretation

**Random Forest achieved the highest reported Kaggle F1 score of 0.786.**

This was consistent with its strong internal classification performance.

Decision Tree achieved a competitive F1 score of 0.765, suggesting that simpler classification approaches could also perform effectively on this dataset.

K-Nearest Neighbours achieved an F1 score of 0.602.

The Neural Network achieved a lower F1 score of 0.450.

Support Vector Machine recorded an F1 score of zero, reflecting its failure to correctly identify positive cases in the reported competition submission.

### Important Note

These Kaggle results were obtained during the original university assessment and are documented in the submitted project report.

The original Kaggle competition submissions are no longer directly accessible.

Therefore, the scores presented here are historical results rather than independently reproduced evaluations.

---

## 10. Recommended Model: Random Forest

Random Forest was identified as the strongest overall classification algorithm.

### Reported Performance

- **Highest internal accuracy:** 83.924% (V1)
- **Highest Cohen's Kappa:** 0.645 (V2 and V3)
- **Highest reported Kaggle F1:** 0.786

The original assessment recommended **Random Forest V2**, which used median/mode imputation while retaining the original class distribution.

### Why Random Forest?

Random Forest demonstrated:

- Strong classification accuracy
- Competitive recall and precision
- Consistent performance across preprocessing configurations
- Stronger reported Kaggle performance than the other algorithms

From a business perspective, identifying applicants likely to default is particularly important because false-negative predictions can expose financial institutions to potential losses.

However, further validation would be required before considering deployment in a real lending environment.

---

## 11. Technical Challenges

Several technical challenges were encountered during model development.

### Missing Values

Removing incomplete observations significantly reduced the available dataset.

Median and mode imputation were investigated as alternatives to preserve observations.

### Class Imbalance

The original dataset contained more non-default cases than default cases.

Balanced experimental configurations were created to investigate the effect on model performance.

### Neural Network Configuration

The KNIME Neural Network workflow required numeric input features.

Categorical variables were converted into numeric representations, and original string columns were removed to resolve input compatibility issues.

### Kaggle Prediction Errors

Some prediction workflows initially produced missing outputs because incomplete rows were removed from the competition dataset.

The prediction pipelines were adjusted to preserve the required prediction rows.

### Support Vector Machine Performance

The SVM models experienced difficulties identifying the positive class.

This highlighted the importance of algorithm configuration, preprocessing and evaluation when applying machine learning to financial datasets.

---

## 12. Project Limitations

Although the project demonstrated practical machine learning techniques, several limitations should be acknowledged.

- Some preprocessing operations were performed before the train/test split, introducing potential data leakage.
- Class balancing before splitting may have affected the reliability of model evaluation.
- Certain ROC/AUC results require further investigation.
- Model performance varied across preprocessing configurations.
- The Kaggle results are historical and have not been independently reproduced.
- The models were not deployed in a production environment.
- Fairness, calibration and the financial costs of classification errors were not comprehensively evaluated.

Consequently, the reported performance metrics should be interpreted as exploratory academic results.

---

## 13. Business Insights

The project demonstrates how machine learning can support credit risk analysis by identifying patterns associated with loan defaults.

Key insights include:

1. Ensemble methods such as Random Forest can provide competitive performance on structured financial datasets.
2. Data preprocessing choices can materially influence classification results.
3. Classification accuracy alone is insufficient when evaluating loan default prediction.
4. Recall and precision are important because different classification errors have different business consequences.
5. External evaluation can provide additional evidence about model performance.

The findings demonstrate the potential value of predictive analytics while highlighting the importance of robust validation.

---

## 14. Project Background

**Institution:** University of Technology Sydney (UTS)

**Academic Subject:** Introduction to Data Analytics (31250)

**Project Type:** Applied Machine Learning and Predictive Analytics

**Technology:** KNIME Analytics Platform

Originally developed during my undergraduate studies at the University of Technology Sydney, this project applies supervised machine learning techniques to a financial risk assessment problem.

The project demonstrates practical experience in data preprocessing, classification modelling, performance evaluation and interpreting analytical findings to support business decision-making.
## 15. Skills Demonstrated

- Applied Data Science
- Predictive Analytics
- Supervised Machine Learning
- Data Cleaning and Preprocessing
- Classification Modelling
- Model Evaluation
- Experimental Design
- KNIME Workflow Development
- Credit Risk Analysis
- Business-Oriented Data Interpretation

---

## Author

**Avishek Gaire**

Biomedical Science undergraduate interested in data analytics, machine learning, and applying computational techniques to real-world business problems.
