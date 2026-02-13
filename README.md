# Email Spam Detection

> This project develops a classification system to automatically distinguish between "Spam" and "Ham" (legitimate) emails using the Enron dataset.

# Data Insights
The analysis was performed on the Enron Spam Data, consisting of 33,716 emails.

**Balanced Classes**: The dataset is nearly perfectly balanced, with 50.9% spam and 49.1% ham, eliminating the need for oversampling or synthetic data generation.

**Data Quality**: Only a tiny fraction (0.15%) of messages were null, which were handled by concatenating the "Subject" and "Message" fields to ensure no data loss.

**Temporal Range**: The data includes timestamps, providing context for the evolution of communication patterns but were not used during modeling.

# Results 

|Model |Accuracy |Precision (Spam) |Recall (Spam)|
|-|-|-|-|
|Naive Bayes |98.5% | 0.97 |1.00|
|Random Forest |99.9% | 1.00 | 1.00|
