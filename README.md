# Your First Unsupervised Learning Model — K-Means on Mall Customers

This project is part of a YouTube series on unsupervised learning models.  
In this notebook, we use the K-Means clustering algorithm to explore customer segmentation with the [Mall Customers dataset](https://www.kaggle.com/datasets/shwetabh123/mall-customers).  

---

## What You’ll Learn
- How to prepare data for clustering (feature selection and scaling)  
- How to decide on the number of clusters using the Elbow Method and Silhouette Score  
- How to run K-Means clustering in Python with scikit-learn  
- How to visualize clusters and centroids  
- How to summarize cluster profiles for business insights  
- How to generate a GIF animation showing K-Means convergence step by step  

---

## Dataset
The dataset contains demographic and behavioral information for mall customers:  
- CustomerID  
- Gender  
- Age  
- Annual Income (k$)  
- Spending Score (1–100)  

For this project, we focus on Annual Income and Spending Score as the main features to cluster.

---

## Requirements
Install dependencies with:

```bash
pip install -r requirements.txt
