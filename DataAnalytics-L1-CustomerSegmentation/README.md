# Customer Segmentation Using RFM Analysis and K-Means Clustering

## Oasis Infobyte – Data Analytics Internship
**Level 1 | Task 2 – Customer Segmentation**

## Project Overview

This project focuses on segmenting retail customers based on their purchasing behaviour using RFM (Recency, Frequency, and Monetary) analysis and K-Means clustering. The objective is to identify meaningful customer groups and develop targeted marketing strategies to improve customer engagement, retention, and revenue.

## Project Objectives

- Clean and preprocess retail transaction data.
- Analyze customer purchasing patterns and spending behaviour.
- Calculate key customer purchasing metrics.
- Perform RFM feature engineering.
- Identify a suitable number of clusters using the Elbow Method.
- Segment customers using K-Means clustering.
- Develop targeted marketing recommendations.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

1. Data loading and initial inspection
2. Data cleaning and preprocessing
3. Customer purchasing metrics
4. RFM feature engineering
5. Log transformation and feature standardization
6. Elbow Method for cluster selection
7. K-Means clustering
8. Customer segment visualization
9. Customer segment profiling
10. Marketing recommendations and conclusion
11. Exporting segmentation results

## Dataset Details

- Dataset Name: Online Retail Dataset
- File Name: OnlineRetail.csv
- Total Rows: 541,909
- Total Columns: 8
- Original Unique Customers: 4,372
- Unique Customers After Cleaning: 4,338
- Dataset Period: December 2010 – December 2011
- Customer Segments: 4
- Engineered Features: Recency, Frequency and Monetary

## Dataset Attributes

- InvoiceNo – Unique invoice or transaction number
- StockCode – Product identification code
- Description – Product description
- Quantity – Number of units purchased
- InvoiceDate – Date and time of the transaction
- UnitPrice – Price per product unit
- CustomerID – Unique customer identification number
- Country – Customer's country

## Dataset Summary

- Total customers after preprocessing: 4,338
- Original dataset attributes: 8
- Engineered features: Recency, Frequency and Monetary
- Customer segments identified: 4

The original dataset is not included in this repository due
to GitHub browser upload size limitations.

## Visualizations

- Elbow Method for customer segmentation
- Customer distribution by cluster
- Purchase frequency vs. customer spending
- Recency vs. customer spending

## Key Business Insights

- Champions represent only 16.55% of customers but contribute approximately 64.73% of analyzed sales revenue.
- Inactive customers represent the largest customer segment, accounting for 35.71% of customers.
- Regular customers demonstrate moderate purchasing frequency and significant revenue contribution.
- Promising customers have purchased relatively recently but have lower purchasing frequency and spending.
- Customer segmentation enables businesses to design personalized marketing and retention strategies.

## Marketing Recommendations

### Champions
Provide VIP benefits, exclusive offers, loyalty rewards, and personalized product recommendations.

### Regular Customers
Encourage repeat purchases through loyalty programs, cross-selling, and personalized promotions.

### Promising Customers
Offer second-purchase incentives, product recommendations, and targeted engagement campaigns.

### Inactive Customers
Implement reactivation campaigns, personalized reminders, and carefully targeted win-back offers.

## Conclusion

This project demonstrates how RFM analysis and K-Means clustering can transform transactional data into actionable customer insights. The four identified customer segments provide a foundation for targeted marketing, customer retention, and revenue optimization.

The analysis is based on historical purchasing behaviour and excludes cancelled transactions and returns. Customer value represents observed historical spending rather than predicted future customer lifetime value.

## Author

Kotra Sahithi
