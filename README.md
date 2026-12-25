# Credit Card Customer Segmentation Using Unsupervised Machine Learning

## Project Overview
This project applies unsupervised machine learning techniques to segment credit card customers based on their spending behavior, payment patterns, balances, and credit usage.

## Dataset
Credit Card Dataset for Clustering from Kaggle.
- Original records: 8,950
- Original columns: 18
- Features used: 17
- Missing values handled using median imputation.
- CUST_ID removed because it is an identifier.

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- SciPy
- Google Colab

## Methodology
1. Data inspection and preprocessing
2. Missing value treatment using median imputation
3. Feature scaling using StandardScaler
4. K-Means clustering with K values from 2 to 10
5. Elbow Method and Silhouette Score evaluation
6. Final K-Means model with 3 clusters
7. Cluster profiling and heatmap visualization
8. Hierarchical Clustering on a random sample of 300 customers
9. Dendrogram and cross-tabulation comparison

## Clustering Results
The highest Silhouette Score was obtained at K=3, with a score of approximately 0.251.

Three customer segments were identified:
- Cluster 0: High-Value Active Customers
- Cluster 1: Low-Spending Occasional Customers
- Cluster 2: Cash Advance-Oriented Customers

## Business Value
Customer segmentation can help financial institutions develop targeted marketing campaigns, improve customer engagement, personalize services, and monitor cash advance behavior.

## Project Structure
- data/: Original dataset
- notebooks/: Complete Jupyter Notebook
- reports/: Clustering visualizations
- requirements.txt: Required Python libraries

## How to Run
1. Clone this repository.
2. Install dependencies using `pip install -r requirements.txt`.
3. Open the notebook in Jupyter or Google Colab.
4. Run all notebook cells.

## Conclusion
K-Means provided practical customer segments, while Hierarchical Clustering offered an additional view of customer relationships. The project demonstrates how unsupervised learning can support data-driven customer segmentation.
