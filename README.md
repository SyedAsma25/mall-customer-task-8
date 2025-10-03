# Mall Customer Segmentation using K-Means Clustering

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Algorithm](https://img.shields.io/badge/Algorithm-K--Means-yellow.svg)
![Libraries](https://img.shields.io/badge/Libraries-Scikit--learn%20%7C%20Pandas-orange.svg)

---

### 🎯 **Project Goal**

The goal of this project is to identify distinct segments of mall customers based on their annual income and spending score. By applying the **K-Means clustering algorithm**, an unsupervised learning technique, we can uncover natural groupings in the data. These segments can provide valuable insights for targeted marketing strategies.

---

### 📂 **Dataset**

The project uses the **"Mall Customers"** dataset, which includes the following key features for 200 customers:
* `Annual Income (k$)`
* `Spending Score (1-100)`: A score assigned by the mall based on customer behavior.

---

### ⚙️ **Clustering Workflow**

1.  **Data Exploration**: The dataset is loaded and visualized to understand the distribution of customers.
2.  **Finding Optimal K**: The **Elbow Method** is implemented to determine the optimal number of clusters (K). We calculate the Within-Cluster Sum of Squares (WCSS) for a range of K values and identify the "elbow point" on the plot.
3.  **Model Training**: A K-Means model is trained on the data using the optimal K identified in the previous step.
4.  **Cluster Visualization**: The resulting customer segments are visualized on a 2D scatter plot, with each cluster color-coded and centroids marked.
5.  **Performance Evaluation**: The quality of the clustering is quantitatively assessed using the **Silhouette Score**.

---

### 💡 **Results and Insights**

The analysis successfully identified **5 distinct customer segments**. The optimal number of clusters was determined to be K=5.

![Elbow Method for K-Means](https://placehold.co/600x400/2d3748/ffffff?text=Elbow+Method+Plot)
_The elbow is clearly visible at K=5._

![Customer Segments](https://placehold.co/600x400/4a5568/ffffff?text=Final+Customer+Clusters)

#### Interpreting the Clusters:
- **Cluster 0 (Target):** High income, high spending score.
- **Cluster 1 (Standard):** Average income, average spending score.
- **Cluster 2 (Careful):** High income, low spending score.
- **Cluster 3 (Careless):** Low income, high spending score.
- **Cluster 4 (Sensible):** Low income, low spending score.

The Silhouette Score confirmed that the clusters are well-defined and dense.

---

### 🚀 **How to Use**

1.  Clone the repository.
2.  Ensure you have Python and the required libraries (`pandas`, `scikit-learn`, `matplotlib`, `seaborn`) installed.
3.  Run the `KMeans_Mall_Analysis.ipynb` Jupyter Notebook.
