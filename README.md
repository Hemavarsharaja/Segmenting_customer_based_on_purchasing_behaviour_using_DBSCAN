# Segmenting_customer_based_on_purchasing_behaviour_using_DBSCAN
📌 Project Title

Customer Clustering using DBSCAN Algorithm

📖 Introduction

Customer clustering is an unsupervised learning technique used to group customers based on similarities in their behavior and attributes. Unlike partition-based methods, density-based clustering identifies groups based on data point density and can also detect noise or outliers.

This project uses DBSCAN (Density-Based Spatial Clustering of Applications with Noise) to cluster customer data and analyze patterns in customer behavior.

🎯 Objective of the Project

To apply DBSCAN for customer clustering

To understand density-based clustering concepts

To identify noise and outliers in the dataset

To compare DBSCAN with other clustering methods

🧠 Algorithm Used – DBSCAN

Groups points that are closely packed together

Uses two main parameters:

eps (ε): Maximum distance between two points to be considered neighbors

min_samples: Minimum number of points to form a dense region

Does not require predefined number of clusters

Can identify noise points

🛠️ Tools & Technologies Used

Programming Language: Python

Platform: Jupyter Notebook

Libraries Used:

pandas

numpy

matplotlib

scikit-learn

📂 Dataset Description

Customer dataset with numerical features

Example features:

Annual Income (k$)

Spending Score

No target labels (unsupervised learning)

⚙️ Project Workflow

Load and explore the dataset

Select relevant features

Scale the data

Determine optimal eps using K-Distance Graph

Apply DBSCAN clustering
📈 Results

DBSCAN was tested with different eps values

For smaller eps values, most points were classified as noise

For larger eps values, all points formed a single cluster

This indicates overlapping and varying density in the dataset

Visualize and interpret results
