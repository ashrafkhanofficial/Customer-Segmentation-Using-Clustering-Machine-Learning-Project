# Customer Segmentation Using Clustering

## Project Overview

This project focuses on implementing and comparing multiple unsupervised machine learning algorithms for customer segmentation. The objective is to analyze how different clustering techniques identify patterns, relationships, and customer groups from unlabeled data.

Customer segmentation is a fundamental business analytics task that enables organizations to understand customer behavior, improve marketing strategies, and support data-driven decision-making.

The project compares the performance, interpretability, and clustering behavior of several popular unsupervised learning algorithms.

---

## Objectives

The primary objectives of this project are:

* Perform exploratory data analysis on customer data
* Apply multiple clustering algorithms
* Compare clustering techniques on the same dataset
* Analyze cluster formation and cluster quality
* Identify customer segments for business interpretation
* Evaluate the strengths and limitations of different clustering approaches

---

## Dataset

### Dataset Used

**Mall Customer Segmentation Dataset**

The dataset contains demographic and spending information of mall customers, including features such as:

* Customer ID
* Gender
* Age
* Annual Income
* Spending Score

The goal is to identify meaningful customer groups without using predefined labels.

---

## Project Workflow

### 1. Exploratory Data Analysis (EDA)

Performed comprehensive exploratory analysis including:

* Dataset inspection
* Data type analysis
* Missing value analysis
* Duplicate analysis
* Statistical summaries
* Feature distribution analysis

### Visualizations

* Customer demographic distributions
* Age distribution
* Annual income distribution
* Spending score distribution
* Pairwise feature relationships
* Correlation analysis

---

## Feature Selection and Data Preparation

Performed preprocessing and feature selection to prepare the dataset for clustering.

### Steps Included

* Feature selection
* Data cleaning
* Numerical feature scaling
* Data normalization

---

# Clustering Algorithms

The following clustering algorithms were implemented and compared:

## 1. K-Means Clustering

K-Means clustering was used to partition customers into groups based on similarity.

### Techniques Applied

* Elbow Method
* Cluster visualization
* Cluster interpretation

### Objectives

* Determine the optimal number of clusters
* Analyze customer group characteristics
* Evaluate cluster separation

---

## 2. Hierarchical Clustering

Hierarchical clustering was performed to analyze the hierarchical relationships among customers.

### Techniques Applied

* Agglomerative clustering
* Dendrogram analysis
* Cluster visualization

### Objectives

* Identify natural cluster structures
* Compare hierarchical relationships with K-Means clusters
* Evaluate cluster interpretability

---

## 3. DBSCAN Clustering

DBSCAN clustering was implemented to detect arbitrarily shaped clusters and identify outliers.

### Techniques Applied

* Density-based clustering
* Outlier detection
* Noise point identification

### Objectives

* Discover naturally occurring clusters
* Identify anomalous customer behavior
* Compare density-based clustering with partition-based clustering

---

## Clustering Evaluation and Comparison

Multiple techniques were used to evaluate and compare clustering performance:

* Elbow Method
* Dendrogram Analysis
* Cluster Visualization
* Outlier Detection
* Cluster Shape Analysis
* Interpretability Assessment

---

## Comparison of Clustering Algorithms

| Feature            | K-Means      | Hierarchical | DBSCAN    |
| ------------------ | ------------ | ------------ | --------- |
| Cluster Shape      | Spherical    | Hierarchical | Arbitrary |
| Number of Clusters | User Defined | User Defined | Automatic |
| Outlier Detection  | No           | Limited      | Yes       |
| Scalability        | High         | Moderate     | Moderate  |
| Interpretability   | High         | High         | Moderate  |
| Handles Noise      | No           | Limited      | Yes       |

---

## Business Interpretation

The identified customer segments can be used for:

* Targeted marketing campaigns
* Customer behavior analysis
* Customer retention strategies
* Personalized recommendations
* Revenue optimization
* Business intelligence and decision-making

Example customer groups may include:

* High income / high spending customers
* High income / low spending customers
* Budget-conscious customers
* Premium customers
* Potential target customers

---

## Project Structure

```text
customer_segmentation_clustering/

├── notebook/
│   └── customer_segmentation.ipynb
│
├── images/
│   ├── eda
│   ├── kmeans
│   ├── hierarchical
│   └── dbscan
│
├── report/
│   └── clustering_report.pdf
│
├── requirements.txt
└── README.md
```

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* SciPy

---

## Key Concepts Demonstrated

* Unsupervised Machine Learning
* Customer Segmentation
* K-Means Clustering
* Hierarchical Clustering
* DBSCAN
* Density-Based Learning
* Cluster Visualization
* Outlier Detection
* Exploratory Data Analysis
* Business Analytics

---

## Results

The experiments demonstrate that:

* Different clustering algorithms identify different underlying data structures.
* K-Means performs well when clusters are compact and well separated.
* Hierarchical clustering provides interpretable hierarchical relationships.
* DBSCAN effectively detects noise points and arbitrarily shaped clusters.
* Cluster interpretation plays a critical role in business decision-making.

---

## Conclusion

This project demonstrates how multiple unsupervised learning algorithms can be applied to the same dataset to discover hidden patterns and customer groups. The comparative analysis highlights the strengths and limitations of each clustering technique and illustrates how customer segmentation can support data-driven business strategies.

---

## Author

**Ashraf Khan**

Machine Learning | Artificial Intelligence | Data Science
