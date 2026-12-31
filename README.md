Customer Churn Exploration and Baseline Model

Project Overview

This project explores subscription customer churn data and builds a baseline machine learning model to predict whether a customer will leave a subscription service.

Dataset

- Total records: 800
- Target column: "churned"
- 0 = No churn
- 1 = Churn

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

Project Steps

1. Data loading and exploration
2. Missing value analysis and handling
3. Churn rate calculation
4. Data visualization
5. Categorical feature encoding
6. Train-test split (80:20)
7. Logistic Regression model training
8. Model evaluation
9. Class-balanced Logistic Regression
10. Baseline model comparison

Model Results

Metric| Original Model| Balanced Model
Accuracy| 78.13%| 73.75%
Precision| 69.44%| 55.56%
Recall| 51.02%| 71.43%
F1-score| 59%| 62.5%

Baseline Model

- Accuracy: 69.38%
- Predicts no churn for every customer.

Conclusion

The balanced Logistic Regression model improved churn detection and achieved a higher F1-score than the original Logistic Regression model. Both models performed better than the simple no-churn baseline in accuracy.

Project Notebook

See the uploaded ".ipynb" notebook in this repository for the complete code, visualizations, and model evaluation.
