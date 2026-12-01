# Mammographic Mass Classification

University project for the Machine Learning in Embedded Systems course.
Predicts whether a breast mass is benign (0) or malignant (1) using the
UCI Mammographic Mass dataset (961 samples).

## Features used
Age, Shape, Margin, Density (BI-RADS is excluded as recommended by the dataset description).

## Methods
- Logistic Regression
- KNN (k = 1, 3, 5, 7, 9)
- SVM (linear, rbf, poly, sigmoid)
- Decision Tree (max_depth = 3, 5, 10, None)
- Gaussian Naive Bayes
- MLP (5 experiments: architecture, optimizer, learning rate, activation)

## Setup
- 70/30 stratified train-test split (random_state=42)
- Missing values imputed using training-set statistics only (no data leakage)
- Evaluated with accuracy, F1, precision, recall and confusion matrices

## Run
1. Download `mammographic_masses.data` from the
   [UCI repository](https://archive.ics.uci.edu/dataset/161/mammographic+mass)
2. Install dependencies: `pip install numpy pandas matplotlib scikit-learn`
3. Run the notebook / script
