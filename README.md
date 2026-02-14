Iris Classification – Supervised ML Assignment 3
Problem Statement

Build a machine learning classification system to automatically predict the species of an Iris flower using its physical measurements.

Models implemented:

a) Logistic Regression

b) K-Nearest Neighbors (KNN)

c) Gaussian Naive Bayes

-- Dataset

The Iris dataset contains 150 samples evenly distributed across 3 species:

a) Iris-setosa

b) Iris-versicolor

c) Iris-virginica

Features:

Sepal Length

Sepal Width

Petal Length

Petal Width

-- Methodology

50/50 train-test split (stratified)

Feature scaling using StandardScaler

Model evaluation using:

1) Accuracy

2) Precision (macro)

3) Recall (macro)

4) F1-score (macro)

-- KNN hyperparameter tuning using GridSearchCV

Pipeline used to avoid data leakage

-- Results

All three models achieved ~98–99% accuracy.
Logistic Regression was selected as the best model due to:

Simplicity

Interpretability

Stability

Minimal hyperparameter tuning

-- Conclusion

Since the Iris dataset is clean and well-separated, multiple classification algorithms perform almost perfectly. Model selection is therefore based on interpretability rather than performance difference