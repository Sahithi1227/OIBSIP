
Data Analytics Intern – OASIS INFOBYTE
# Credit Card Fraud Detection

## OASIS INFOBYTE – Data Analytics Internship
**Level 2 | Task 3**

## Project Overview

This project develops a machine learning-based fraud detection system to identify fraudulent credit card transactions in a highly imbalanced dataset. It combines exploratory data analysis, feature engineering, class imbalance handling, model evaluation and classification threshold optimization.

## Objectives

- Analyze fraudulent and legitimate transaction patterns.
- Handle severe class imbalance.
- Compare machine learning classification models.
- Optimize the classification threshold.
- Identify important features influencing fraud detection.
- Analyze missed fraud cases and false alerts.

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Project Workflow

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Feature engineering
5. Class imbalance handling
6. Model training and comparison
7. Classification threshold optimization
8. Final test evaluation
9. Feature importance analysis
10. Classification error analysis
11. Model serialization and result export

## Final Model

- **Algorithm:** Weighted Random Forest Classifier
- **Optimized Threshold:** 0.34
- **Test Transactions:** 42,559
- **Actual Fraudulent Transactions:** 71
- **Input Features:** 33

## Model Performance

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 99.95% |
| Precision | 88.71% |
| Recall | 77.46% |
| F1 Score | 82.71% |
| ROC AUC | 95.19% |
| Average Precision | 77.87% |

## Threshold Optimization

| Metric | Default (0.50) | Optimized (0.34) |
|---|---:|---:|
| Precision | 90.00% | 88.71% |
| Recall | 76.06% | 77.46% |
| F1 Score | 82.44% | 82.71% |
| Frauds Detected | 54 | 55 |
| Frauds Missed | 17 | 16 |
| False Alerts | 6 | 7 |

The optimized threshold improved fraud detection recall and F1 score at the cost of one additional false alert on the test dataset.

## Top Five Important Features

| Feature | Importance |
|---|---:|
| V14 | 16.61% |
| V10 | 13.71% |
| V12 | 10.10% |
| V17 | 8.35% |
| V4 | 8.23% |

The top five features collectively account for approximately 56.99% of the Random Forest feature importance.

## Key Findings

- The model successfully identified 55 out of 71 fraudulent test transactions.
- Only seven legitimate transactions were incorrectly flagged.
- Threshold optimization improved fraud detection sensitivity.
- Accuracy alone is insufficient for evaluating highly imbalanced datasets.
- Anonymized transaction features contributed substantially to model predictions.

## Business Recommendations

- Implement risk-based transaction monitoring.
- Use suspicious transaction alerts for further investigation.
- Continuously monitor model performance and emerging fraud patterns.
- Periodically retrain models using updated transaction data.
- Optimize classification thresholds according to financial losses and investigation costs.

## Project Files

- Jupyter Notebook containing the complete analysis
- Threshold optimization results
- Validation threshold comparison
- Final test performance
- Classification report
- Feature importance results
- Top five important features
- Error analysis summary
- Fraud prediction results
- Saved model with fitted scaler and optimized threshold

## Limitations

The model requires the same engineered input features used during training. Anonymized features limit direct business interpretation, and the model still misses some fraudulent transactions. Further validation is necessary before real-world deployment.

## Conclusion

The weighted Random Forest model demonstrated strong fraud detection performance despite severe class imbalance. Threshold optimization improved the balance between fraud detection and false alerts, demonstrating the potential of machine learning in financial risk management.

## Author

**Kotra Sahithi**
