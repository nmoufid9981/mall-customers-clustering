# Mall Customers Segmentation using Clustering

## Project Description

This project focuses on customer segmentation using unsupervised machine learning techniques.  
The goal is to group mall customers into different clusters based on their purchasing behavior and annual income.

Customer segmentation helps businesses better understand customer profiles and improve marketing strategies.

---

## Dataset

The dataset used is **Mall Customers Dataset** and contains the following features:

- CustomerID
- Genre
- Age
- Annual Income (k$)
- Spending Score (1–100)

---

## Exploratory Data Analysis (EDA)

Several visualizations were performed to better understand the dataset:

- Pie chart for gender distribution
- Histograms for:
  - Age
  - Annual Income
  - Spending Score
- Scatter plots
- Correlation matrix

These visualizations helped identify natural customer groupings.

---

## Data Preprocessing

The following preprocessing steps were applied:

- Feature selection
- Data normalization using `StandardScaler`

Selected features for clustering:

- Annual Income (k$)
- Spending Score (1–100)

---

## Clustering Algorithms

### Agglomerative Hierarchical Clustering

- Dendrogram visualization
- Hierarchical cluster formation
- Silhouette Score evaluation

---

### KMeans Clustering

- Elbow Method used to determine optimal number of clusters
- KMeans++ initialization
- Silhouette Score evaluation

---

### DBSCAN

- Density-based clustering
- Outlier detection
- `eps` selected using k-distance graph
- Silhouette Score evaluation

---

## Model Comparison

| Algorithm      | Advantages                         | Limitations                        |
|----------------|----------------------------------|------------------------------------|
| KMeans         | Fast and simple                   | Requires choosing k                |
| Agglomerative  | Good hierarchy visualization      | Computationally expensive          |
| DBSCAN         | Detects noise and outliers        | Sensitive to parameters            |

---

## Results

The clustering algorithms successfully identified different customer profiles such as:

- High income & high spending customers  
- High income & low spending customers  
- Average customers  
- Low income customers  

---

## Visualizations

### Agglomerative Clustering
![Agglomerative Clusters](images/agglo_clusters.png)

---

### KMeans Clusters
![KMeans Clusters](images/kmeans_clusters.png)

---

### DBSCAN Clusters
![DBSCAN Clusters](images/dbscan_clusters.png)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Installation

Install required libraries:

```bash
pip install -r requirements.txt
```
## Run the Project

Launch Jupyter Notebook:
jupyter notebook

---

## Conclusion

This project demonstrates the effectiveness of clustering techniques for customer segmentation.
Different algorithms (KMeans, Agglomerative Clustering, and DBSCAN) were applied and compared.
KMeans provided clear and well-balanced clusters, while DBSCAN helped identify noise and outliers.
These insights can be used to improve marketing strategies and customer targeting.

---

## Author
- **Name:** Nouhaila Moufid  
- **Program:** Information Systems Engineering  
- **Project:** Mall Customers Segmentation using Clustering
