Data Analytics Intern | Oasis Infobyte

**Internship:** OIBSIP  
**Track:** Data Analytics  
**Level:** 2  

# 🍷 Wine Quality Prediction Using Machine Learning

## 📌 Project Overview

This project was developed as part of the Data Analytics Internship at Oasis Infobyte (OIBSIP) – Level 2, Task 2.

The objective is to develop a machine learning classification system that predicts wine quality as Low, Medium or High based on physicochemical properties.

## 🎯 Project Objectives

- Perform data cleaning and exploratory data analysis.
- Analyze chemical properties influencing wine quality.
- Identify and address class imbalance.
- Train and compare multiple classification models.
- Evaluate models using appropriate performance metrics.
- Identify important chemical features.
- Predict wine quality for custom input samples.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## 📊 Dataset Features

The dataset contains 11 physicochemical input features:

- Fixed acidity
- Volatile acidity
- Citric acid
- Residual sugar
- Chlorides
- Free sulfur dioxide
- Total sulfur dioxide
- Density
- pH
- Sulphates
- Alcohol

The target variable was categorized into Low, Medium and High wine quality.

## ⚙️ Project Workflow

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Correlation and chemical feature analysis
5. Quality categorization and class imbalance analysis
6. Stratified train-test splitting
7. Model training and 5-fold stratified cross-validation
8. Model performance comparison
9. Classification reports and confusion matrices
10. Random Forest feature importance analysis
11. Custom wine quality prediction
12. Model serialization and result export

## 🤖 Machine Learning Models

- Majority Class Baseline
- Random Forest Classifier
- SGD Classifier
- Support Vector Classifier (SVC)

## 📈 Model Performance

| Model | Test Accuracy | Macro F1 | Balanced Accuracy |
|---|---:|---:|---:|
| Support Vector Classifier | 70.96% | 56.81% | 73.23% |
| SGD Classifier | 73.16% | 54.40% | 63.13% |
| Random Forest | 81.99% | 41.67% | 40.24% |
| Majority Baseline | 81.62% | 29.96% | 33.33% |

Support Vector Classifier was selected based on its highest cross-validation Macro F1 score and superior balanced classification performance.

## 🔍 Key Findings

- Medium-quality wines represented the majority of the dataset.
- Overall accuracy alone was insufficient for evaluating imbalanced classification models.
- SVC achieved a balanced accuracy of 73.23%.
- SVC correctly identified 30 out of 37 High-quality test samples.
- Sulphates, alcohol and volatile acidity were the three leading features according to Random Forest feature importance.

## 🧪 Feature Importance

| Chemical Feature | Importance |
|---|---:|
| Sulphates | 16.16% |
| Alcohol | 15.57% |
| Volatile Acidity | 13.52% |
| Total Sulfur Dioxide | 8.44% |
| Citric Acid | 7.58% |

The top three features accounted for 45.25% of the total Random Forest feature importance.

## 🔮 Custom Wine Quality Predictions

| Wine Sample | Predicted Quality |
|---|---|
| Sample 1 | Low |
| Sample 2 | Medium |
| Sample 3 | High |

The trained model successfully generated predictions for three hypothetical wine samples using their chemical properties.

## 📁 Project Deliverables

- Complete Jupyter Notebook
- Cross-validation results
- Model performance comparison
- Classification report
- Feature importance analysis
- Custom wine predictions
- Prediction probabilities
- Test dataset predictions
- Serialized SVC model pipeline

## ⚠️ Limitations

- Significant class imbalance.
- Limited precision for minority quality categories.
- SVC classification decisions may differ from the highest estimated class probability.
- Custom samples are hypothetical and have not been independently validated.
- The saved model is a reusable prototype rather than a production-deployed application.

## 🚀 Future Scope

- Hyperparameter optimization
- Advanced class imbalance handling
- Additional training datasets
- Probability calibration and evaluation
- Interactive web application deployment
- Independent laboratory validation

## 🏁 Conclusion

This project demonstrates the application of machine learning and data analytics to wine quality classification. The selected SVC model provides more balanced class-level performance than the other evaluated models, highlighting the importance of appropriate evaluation metrics when working with imbalanced datasets.

## 👩‍💻 Author

**Kotra Sahithi**


**Task:** 2 – Wine Quality Prediction

#OIBSIP #OasisInfobyte #DataAnalytics #MachineLearning #Python
