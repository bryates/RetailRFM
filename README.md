# Analyzing Recency, Frequency, and Monetary Value from public online retail data
## Skills
Python: Pandas, Matplotlib</br>
Analysis: RFM Analysis, Data Visualization</br>
Business: Customer Segmentation, Market Analysis

## Executive Summary
This project applied RFM (Recency, Frequency, Monetary) analysis to public online retail data, segmenting customers into four distinct groups. The analysis revealed that a small group of high-value buyers drives the majority of revenue, while a large segment is at risk of churn. These insights enable targeted strategies—such as loyalty rewards, up-sell campaigns, seasonal promotions, and win-back initiatives—to improve retention and recover lost sales.

## Business Problem
How can we maximize the lifetime value of our most important customers while reducing revenue lost to churn?

## Methodology
We applied RFM clustering to translate raw transaction data into actionable customer insights.
1. Performed **exploratory data analysis** (EDA) on a public online retail data set.
2. Clustered customers using **RFM analysis** to identify distinct segments.
    - **Visualized** the clusters and identified key customer segments.
3. Identified 4 distinct customer segments based on observed RFM trends, including high-value, moderate-value, occasional bulk buyers, and at-risk of churn.

| Cluster | Customer Type | Actionable Business Strategy |
| --- | --- | --- |
| Cluster 1 | Buys often, spends a lot | Loyalty program, early access to products, personalized thank-you |
| Cluster 2 | Potential loyalists (last purchase just over a week ago) | Up-sell with custom recommendations |
| Cluster 3 | Infrequent, buys in bulk | Notify when items are restocked or seasonal deals, offer bulk discount |
| Cluster 4 | Potential churn | Try to win back with discounts or reminder emails |

Despite being only 2 customers, Cluster 1 drives 58% of revenue.

![Revenue by cluster](ClusterRevenue.png)

## Results & Business Recommendations:
This RFM analysis identified 4 distinct customer segments, providing actionable insights for improving customer retention and market analysis.
Based on these findings, I recommend we:
1. Prioritize high‑value customers with loyalty incentives, early access to products, and personalized thank‑you messages.
2. Up-sell moderate buyers with personalized recommendations to increase spend and convert them into loyal customers.
3. Engage bulk buyers with restock notifications, seasonal promotions, and bulk discount offers.
4. Implement a win‑back campaign for at‑risk customers; recovering just 20% could yield $300K in annual sales.