# Movie Clustering Project (K-means & DBSCAN)

## Hands-on Description

This assignment applies unsupervised machine learning techniques to cluster movies from the TMDB 5000 Movies dataset. The goal is to group movies based on similarities in their numerical features and compare the performance of different clustering algorithms.

## Dataset

The dataset used is the TMDB 5000 Movies dataset, which contains information about movies such as:

* Budget
* Revenue
* Popularity
* Vote Average
* Other numerical attributes

Only numerical features were used for clustering.

## Methods Used

### 1. K-means Clustering

* Applied K-means algorithm to group movies into clusters.
* The number of clusters (K) was initially set to 4.
* Each movie was assigned to a cluster based on feature similarity.

### 2. DBSCAN

* Applied DBSCAN clustering algorithm.
* Unlike K-means, DBSCAN does not require specifying the number of clusters.
* It identifies dense regions and labels outliers as noise (-1).

### 3. Evaluation

* Used Silhouette Score to evaluate clustering performance.
* Compared results between K-means and DBSCAN.

### 4. Elbow Method

* Used SSE (Sum of Squared Errors) to determine the optimal number of clusters.
* The optimal K was identified visually from the elbow point.

## Technologies

* Python
* Pandas
* Scikit-learn
* Matplotlib
