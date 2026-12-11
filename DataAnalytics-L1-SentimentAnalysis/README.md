# Airline Customer Sentiment Analysis Using NLP and Machine Learning

## Project Overview

This project focuses on analyzing airline customer feedback using Natural Language Processing (NLP) and Machine Learning to classify tweets into negative, neutral and positive sentiments.

Developed as part of the Oasis Infobyte Data Analytics Internship – Level 1, Task 4.

## Project Objectives

- Analyze customer sentiment distribution and airline feedback.
- Perform comprehensive data cleaning and NLP preprocessing.
- Identify frequently occurring words across sentiment categories.
- Convert textual data into numerical features using TF-IDF.
- Train and compare multiple machine learning classifiers.
- Evaluate model performance and investigate classification errors.
- Demonstrate sentiment prediction using custom customer tweets.
- Provide actionable business recommendations.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- NLTK
- WordCloud
- Scikit-learn
- Joblib
- Google Colab

## Dataset Overview

The dataset contains airline-related customer tweets categorized into three sentiment classes.

| Metric | Value |
|---|---:|
| Final cleaned records | 13,989 |
| Training records | 11,191 |
| Testing records | 2,798 |
| Negative sentiment | 64.46% |
| Neutral sentiment | 20.30% |
| Positive sentiment | 15.24% |
| TF-IDF features | 13,231 |
| Word count reduction | 49.53% |

## Project Workflow

### 1. Data Cleaning and Validation

- Missing value and duplicate analysis.
- Removal of invalid and conflicting text records.
- Data quality verification.

### 2. Exploratory Data Analysis

- Sentiment distribution analysis.
- Airline-wise customer feedback analysis.
- Identification of customer complaint patterns.
- Business-oriented insights.

### 3. Natural Language Processing

- Text normalization.
- Removal of URLs, mentions and unnecessary characters.
- Stopword removal with negation preservation.
- Tokenization and lemmatization.
- Word count analysis before and after preprocessing.

### 4. Text Visualization

- Sentiment-specific word clouds.
- Top 10 frequently occurring words for each sentiment.
- Tweet length distribution before and after preprocessing.

### 5. Feature Engineering

- TF-IDF vectorization.
- Unigram and bigram feature extraction.
- Stratified 80:20 train-test split.
- Five-fold stratified cross-validation.

### 6. Machine Learning Models

- Majority Class Baseline
- Multinomial Naive Bayes
- Logistic Regression
- Linear Support Vector Machine

## Model Performance Comparison

| Model | Accuracy | Macro Precision | Macro Recall | Macro F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 76.91% | 70.13% | 73.43% | 71.52% |
| Linear SVM | 77.41% | 70.63% | 69.55% | 70.04% |
| Naive Bayes | 73.20% | 75.36% | 51.80% | 55.51% |
| Majority Baseline | 64.47% | 21.49% | 33.33% | 26.13% |

## Best Performing Model

Logistic Regression was selected based on its highest cross-validation Macro F1-score, providing a better balance across the imbalanced sentiment classes.

- Cross-validation accuracy: 77.10%
- Cross-validation Macro F1-score: 71.59%
- Test accuracy: 76.91%
- Test Macro F1-score: 71.52%
- Correct predictions: 2,152
- Incorrect predictions: 646
- Misclassification rate: 23.09%

## Error Analysis

Negative-to-neutral classification was the most frequent error, accounting for 37.77% of all misclassifications.

Confusion between negative and neutral sentiments collectively accounted for 59.44% of classification errors.

Five misclassified examples were examined to identify potential challenges involving sarcasm, mixed sentiments, contextual ambiguity and original label inconsistencies.

## Custom Sentiment Prediction

The trained model was demonstrated using nine custom airline customer tweets.

- Negative predictions: 4
- Neutral predictions: 3
- Positive predictions: 2
- Average model-estimated confidence: 71.62%
- Highest prediction confidence: 97.14%

Prediction confidence represents estimated model probability rather than verified prediction accuracy.

## Business Recommendations

- Automate customer feedback monitoring.
- Prioritize negative customer experiences for review.
- Identify recurring operational complaints.
- Improve customer service and satisfaction.
- Support automated customer query routing.
- Introduce human review for ambiguous predictions.
- Continuously improve the model using recent customer feedback.

## Limitations and Future Scope

- Difficulty interpreting sarcasm and indirect criticism.
- Limited contextual understanding.
- Ambiguity between sentiment categories.
- Potential inconsistencies in sentiment labels.
- Future improvements using BERT and other transformer-based models.
- Integration with real-time customer feedback monitoring systems.

## Conclusion

This project demonstrates an end-to-end sentiment analysis workflow combining data analytics, NLP, machine learning, model evaluation and business intelligence.

The resulting system can support airline customer feedback analysis, complaint prioritization and data-driven operational improvements.

## Author

**Kotra Sahithi**

Data Analytics Intern | Oasis Infobyte

#OIBSIP #DataAnalytics #SentimentAnalysis #MachineLearning #NLP
