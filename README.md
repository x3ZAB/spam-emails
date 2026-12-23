# Spam Message Classifier

## Team Members

- Ahmed Mahmoud Ahmed
- Ahmed Ali Ahmed
- Ahmed Abu Khanjar
- Ahmed Ehab Aboelyazid
- Hassan Fahmy
- Hussein Hossam

## Problem

The goal of this project is to classify SMS messages as spam or normal (ham) using machine learning. Spam messages may contain unwanted advertisements, misleading offers, or fraudulent links. The project uses the UCI SMS Spam Collection dataset. Messages are cleaned and converted into numerical features using TF-IDF.

## Models

Two machine learning models were trained and evaluated using an 80/20 stratified train-test split with a fixed random state.

| Model | Accuracy | Precision | Recall |
|---|---:|---:|---:|
| Multinomial Naive Bayes | 95.16% | 100% | 60.94% |
| Logistic Regression | 96.22% | 96.84% | 71.88% |

Both models were tracked and compared using MLflow.

## Best Model

Multinomial Naive Bayes was selected as the final model because it achieved 100% precision on the test dataset with zero false positives. Although Logistic Regression achieved higher accuracy and recall, incorrectly classifying normal messages as spam is considered the more costly mistake in this project. Therefore, Naive Bayes was preferred to reduce the risk of blocking legitimate messages.
