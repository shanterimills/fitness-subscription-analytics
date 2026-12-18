# Project Churn Prediction

## Key Insight

The Logistic Regression model achieved the highest Recall and was selected as the best model for this project.

- Accuracy: 0.805
- Precision: 0.794
- Recall: 0.850

Recall was considered the most important metric because the main objective of churn prediction is to identify customers who are likely to leave the company. The Logistic Regression model achieved the highest Accuracy, Precision and Recall scores, making it the strongest overall performer and the best choice for this business problem. From a business perspective, identifying potential churners early allows the company to take action before customers leave. By targeting these customers with retention efforts, such as personalized outreach, special offers, or enhanced customer support, the company can improve customer retention and reduce revenue loss. 

## Business Impact

The trade-off is that a model optimized for higher recall may identify some customers as potential churners when they were not actually planning to leave. However, in this scenario, the cost of additional retention efforts is often outweighed by the benefit of identifying more at-risk customers before they churn.

Additionally, the Logistic Regression model demonstrated more consistent performance between the training and test datasets, with a train-test accuracy gap of only 0.009. In comparison, the Decision Tree model had a larger gap of 0.025, indicating higher risk of overfitting. This provides additional confidence that the Logistic Regression model will perform reliably on new customer data.

## Recommendation

Based on these findings, recommend implementing the Logistic Regression model to identify customers at risk of churning and prioritize retention efforts toward those customers before they leave the company.  













