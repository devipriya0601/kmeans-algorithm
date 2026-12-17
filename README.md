# kmeans-algorithm
K-Means Clustering using Python
Project Description:

This project implements the K-Means Clustering algorithm, an unsupervised machine learning technique, to group similar data points into 3 different clusters. A sample dataset containing 9 data points and 2 features is created using NumPy. The model identifies cluster labels and calculates the centroids of each cluster using Scikit-learn.

Working Process:
Import Libraries: Imported NumPy, Matplotlib, and K-Means from Scikit-learn for numerical operations, visualization, and clustering.
Create Dataset: Created a sample dataset containing 9 data points with two numerical features using NumPy.
Initialize K-Means Model: Created the K-Means model with n_clusters=3 to divide the dataset into 3 clusters.
Set Random State: Used random_state=42 to ensure consistent and reproducible results.
Set Initialization: Used n_init=10 to run the K-Means algorithm with 10 different centroid initializations.
Model Training: Applied kmeans.fit(x) to train the model and group similar data points into clusters.
Cluster Labels: Used kmeans.labels_ to display the cluster number assigned to each data point.
Centroid Calculation: Used kmeans.cluster_centers_ to calculate and display the coordinates of the 3 cluster centroids.
Result Display: Printed the cluster labels and centroid coordinates to understand how the data points are grouped.
Outcome:

Successfully implemented K-Means Clustering to divide 9 sample data points into 3 different clusters. Identified the cluster labels and calculated the centroid coordinates for each group. This project provides a basic understanding of unsupervised machine learning, data grouping, and centroid calculation using Python.

Tools & Technologies:
Python
NumPy
Matplotlib
Scikit-learn
Jupyter Notebook
