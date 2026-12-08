# Credit Risk Classification Model

Binary classification model built in Python (`pandas`, `scikit-learn`, `matplotlib`) to predict customer credit approval decisions across a 1,000-customer dataset (20 numerical and categorical attributes).

## Methodology
- **Preprocessing:** One-hot encoding of categorical attributes (`pd.get_dummies`) and an 80/20 train-test split (`random_state=42`).
- **Model:** Decision Tree Classifier (`max_depth=3`).

## Test Set Results
- **Accuracy:** 77.50%
- **Precision:** 80.38%
- **Recall:** 90.07%
