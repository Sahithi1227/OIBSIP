Data Analytics Intern – Oasis Infobyte

# House Price Prediction Using Linear Regression

## Oasis Infobyte – Data Analytics Internship
**Level 2 | Task 1**

## Project Overview

This project focuses on predicting house prices using machine learning and identifying relationships between property characteristics and house prices through exploratory data analysis and regression modelling.

## Dataset Description

- Total records: 545
- Original columns: 13
- Encoded columns: 14
- Predictor features: 13
- Target variable: Price
- Training records: 436 (80%)
- Testing records: 109 (20%)

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Project Workflow

1. Dataset loading and understanding
2. Data cleaning and validation
3. Exploratory data analysis
4. Categorical feature encoding
5. Correlation and feature analysis
6. Training and testing data preparation
7. Multiple Linear Regression
8. Model performance evaluation
9. Actual vs predicted price visualization
10. Residual analysis
11. Regression coefficient interpretation
12. Ridge and Lasso Regression comparison
13. Custom house price prediction
14. Business recommendations and conclusion
15. Exporting results and saving the trained model

## Model Performance

| Model | R² Score | RMSE (Approx.) | MAE |
|---|---:|---:|---:|
| Linear Regression | 0.6529 | 1,324,507 | 970,043.40 |
| Ridge Regression | 0.6528 | 1,324,703 | 969,857.90 |
| Lasso Regression | 0.6527 | 1,325,004 | 970,049.76 |

Linear Regression was retained as the final demonstration model because of its interpretability, highest observed R² score and lowest RMSE.

## Key Findings

- Property area has the strongest positive correlation with house prices (0.536).
- Bathrooms have a positive correlation of 0.518 with house prices.
- Air conditioning, parking, number of stories and preferred location are positively associated with property prices.
- Unfurnished properties show a negative correlation with prices.
- Linear Regression explains approximately 65.29% of the variation in test-set house prices.
- Ridge and Lasso Regression produced comparable results at the selected hyperparameter values.
- The model tends to underestimate several higher-priced properties.

## Custom House Price Prediction

A sample property with the following characteristics was evaluated:

- Area: 6,000
- Bedrooms: 3
- Bathrooms: 2
- Stories: 2
- Parking spaces: 2
- Main road access: Yes
- Guest room: Yes
- Basement: No
- Hot water heating: No
- Air conditioning: Yes
- Preferred area: Yes
- Furnishing status: Furnished

**Predicted House Price: 7,380,555.16**

Prices are expressed in the original dataset units.

## Business Applications

- Preliminary real estate price estimation
- Property investment analysis
- Residential property planning
- Data-driven pricing decisions
- Identification of property characteristics associated with higher prices

## Limitations and Future Scope

- Limited dataset size
- Larger prediction errors for several expensive properties
- Additional location and market-related features
- Hyperparameter optimization using cross-validation
- Advanced regression algorithms
- Interactive house price prediction application

The saved model requires the same 13 encoded input features used during training.

## Conclusion

This project demonstrates the practical application of data analytics and machine learning in real estate price prediction. Through data preprocessing, visualization, regression modelling and performance evaluation, meaningful property pricing insights were identified.

## Author

**Kotra Sahithi**
