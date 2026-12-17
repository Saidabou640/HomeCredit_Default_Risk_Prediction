# Home Credit Default Risk Prediction

**GCI World 2026 In-Class Competition**

## Project Overview

This project develops a machine learning model to predict the probability that a client will experience payment difficulties using the Home Credit Default Risk dataset.

The final model uses XGBoost and is evaluated using ROC-AUC.

## Methodology

1. Exploratory data analysis.
2. Missing-value analysis.
3. Feature engineering (five additional features).
4. Numerical and categorical preprocessing.
5. XGBoost training with early stopping.
6. Final model training on all labeled training data.
7. Test prediction generation and submission validation.

## Model Performance

| Metric | Result |
|---|---:|
| Model | XGBoost |
| Validation ROC-AUC | **0.75084** |
| Best boosting iteration | 855 |
| Training samples | 171,202 |
| Test samples | 61,500 |

## Feature Engineering

Five additional features were created:

- Credit-to-income ratio
- Annuity-to-income ratio
- Goods-to-credit ratio
- Children-to-family ratio
- Age in years

## Visualizations

### Target Distribution
![Target distribution](plots/target_distribution.png)

### Missing Values
![Missing values](plots/missing_values.png)

## Repository Structure

- `competition_submission.ipynb`: Final modeling and submission pipeline.
- `plots/`: Selected exploratory visualizations.
- `HomeCredit_columns_description.xlsx - Sheet1.pdf`: Feature descriptions.

## Technologies

Python, Pandas, NumPy, Matplotlib, Scikit-learn, XGBoost, Jupyter Notebook.

## Data

The original competition datasets are not included. Obtain them from the official competition source and place them in the appropriate project directory.

## Acknowledgment

GCI World 2026 In-Class Competition.
