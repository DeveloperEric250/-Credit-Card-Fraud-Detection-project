# Credit Card Fraud Detection Using Machine Learning

An Introduction to Machine Learning project comparing supervised models for detecting
fraudulent credit card transactions in an extremely imbalanced dataset.

## Group Members

| Student Name | Registration Number |
|---|---|
| Nsabimana Eric | 224004141 |
| Ikaze Mahoro Fabiola | 224006443 |

## Project Topic

Credit Card Fraud Detection Using Machine Learning: Addressing Class Imbalance with
SMOTE and Cost-Sensitive Classification.

## Dataset

The project uses the Kaggle ULB Credit Card Fraud Detection dataset:

- **Transactions:** 284,807
- **Fraudulent transactions:** 492
- **Normal transactions:** 284,315
- **Fraud percentage:** approximately 0.172%
- **Dataset source:** https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

The local dataset file is `creditcard.csv`.

## Models

The notebook implements and compares:

- Logistic Regression with SMOTE applied only to the training data
- Random Forest with balanced class weights
- Weighted XGBoost with `scale_pos_weight`

## Evaluation

Models are evaluated using:

- Precision
- Recall
- F1-Score
- ROC-AUC
- Precision-Recall AUC
- Confusion matrices
- Probability-threshold analysis

The weighted XGBoost model achieved its highest F1-Score of **0.8523** at a
probability threshold of **0.7**, with **0.9259 Precision** and **0.7895 Recall**.

## Project Files

- **GitHub Repository:** https://github.com/DeveloperEric250/-Credit-Card-Fraud-Detection-project

- `CreditCardFraudDetection.ipynb` - complete implementation
- `creditcard.csv` - local dataset
- `figures/` - generated charts and result CSV files
- `Final_Credit_Card_Fraud_Detection_Report.docx` - editable Word report
- `Report_CreditCardFraudDetection.pdf` - final PDF report

## Environment

The implementation uses Python and the following libraries:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- imbalanced-learn
- xgboost

Install the required packages with:

```powershell
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost
```

Open and run the notebook:

```powershell
jupyter notebook CreditCardFraudDetection.ipynb
```
