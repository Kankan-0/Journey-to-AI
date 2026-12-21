
# Email Clustering Using K-Means

## Objective
To use unsupervised learning to automatically group emails based on their content and formatting patterns without providing pre-labelled spam data during training.

📓 [Open spam prediction using K-Means Notebook](Kankan_LabAssignment3.ipynb)

## Approach
1. **Load Dataset:** Loaded the `spambase.csv` dataset and explored its features.
2. **Feature Selection:** Selected six features related to promotional words, office communication, exclamation marks, and capital letters.
3. **Hide Class Labels:** Excluded the actual spam labels so K-Means could discover patterns independently.
4. **Feature Scaling:** Used `StandardScaler` to bring all features to a comparable scale.
5. **Clustering:** Applied K-Means with 3 clusters to group similar emails.
6. **Visualization:** Created scatter plots to observe and compare the email clusters.
7. **Model Comparison:** Compared 2 and 3 clusters using the Silhouette Score.
8. **Cluster Analysis:** Examined average feature values to understand and name each cluster.
9. **Evaluation:** Compared actual spam percentages across clusters to assess how effectively spam emails were grouped.

## Expected Outcome
Identify three email behaviour categories:
- Promotional / Spam Blasts
- Urgent / Aggressive Emails
- Normal Office Communication

## Tools & Libraries
Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn.
