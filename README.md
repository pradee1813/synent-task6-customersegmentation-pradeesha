# Customer Segmentation using K-Means Clustering

## Problem Statement

Customer segmentation is an important business strategy used to identify groups of customers with similar purchasing behavior. The objective of this project is to segment mall customers based on their Annual Income and Spending Score using the K-Means Clustering algorithm.

## Dataset Information

* Dataset Name: Mall Customer Dataset
* Source: Kaggle
* Number of Records: 200
* Number of Features: 5

### Dataset Columns

* CustomerID
* Gender
* Age
* Annual Income (k$)
* Spending Score (1-100)

## Objective

* Perform data preprocessing.
* Apply feature scaling using StandardScaler.
* Determine the optimal number of clusters using the Elbow Method.
* Implement K-Means clustering.
* Visualize customer segments.
* Generate business insights from the identified clusters.

## Tools and Technologies

* Python
* Pandas
* Scikit-learn
* Matplotlib
* Google Colab

## Methodology

### Step 1: Data Preprocessing

* Loaded the dataset using Pandas.
* Checked for missing values.
* Selected Annual Income and Spending Score for clustering.

### Step 2: Feature Scaling

* Applied StandardScaler to normalize the selected features.

### Step 3: Elbow Method

* Calculated WCSS values for cluster sizes ranging from 1 to 10.
* Identified the optimal number of clusters as 5.

### Step 4: K-Means Clustering

* Applied the K-Means algorithm with `n_clusters=5`.
* Assigned cluster labels to all customers.

### Step 5: Visualization

* Created scatter plots to visualize customer segments.
* Analyzed the distribution of customers across clusters.

## Results

| Cluster   | Description                                    |
| --------- | ---------------------------------------------- |
| Cluster 0 | Regular Customers                              |
| Cluster 1 | Premium Customers (High Income, High Spending) |
| Cluster 2 | Low Income, High Spending Customers            |
| Cluster 3 | High Income, Low Spending Customers            |
| Cluster 4 | Low Income, Low Spending Customers             |

## Key Insights

1. Premium customers contribute significantly to business revenue and should be targeted with exclusive offers.
2. High-income customers with low spending can be encouraged through personalized marketing campaigns.
3. Low-income customers with high spending exhibit strong purchasing behavior despite budget limitations.
4. Regular customers form a stable customer base and should be retained through loyalty programs.
5. Low-income and low-spending customers represent the least profitable segment.

## Conclusion

This project successfully segmented customers into five distinct groups using the K-Means clustering algorithm. The insights obtained from customer segmentation can help businesses improve marketing strategies, customer retention, and overall profitability.

## Repository Structure

* `Mall_Customers.csv`
* `customer_segmentation.ipynb`
* `elbow_method.png`
* `cluster_plot.png`
* `README.md`

## Author

**Pradeesha S**
B.Tech Artificial Intelligence and Data Science
RVS College of Engineering and Technology
# synent-task6-customersegmentation-pradeesha
