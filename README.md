## Unsupervised Learning: Customer Segmentation with K-Means

### Project Overview

This project was completed as part of my internship at Codvedat Technologies (Level 2 - Task 3).

The goal of this task is to apply unsupervised learning techniques to group similar data points into clusters without predefined labels using K-Means Clustering.

### Objectives
Apply K-Means clustering to the dataset
Determine the optimal number of clusters using:
Elbow Method
Silhouette Score
Visualize clusters in 2D using dimensionality reduction
Interpret clustering results and extract insights

#### Tools & Technologies

Python
pandas
matplotlib
seaborn
scikit-learn
Data Preprocessing

##### The following preprocessing steps were carried out:

Handling missing values
Feature scaling using StandardScaler
Selection of relevant features for clustering
Finding Optimal Clusters
Elbow Method

The elbow method was used to determine the optimal number of clusters by analyzing inertia.

### Observation:

A clear “elbow” point was identified, indicating the best number of clusters.
Silhouette Score

Silhouette analysis was used to validate clustering quality.

### Result:

The chosen number of clusters showed a strong separation between groups.
Model Implementation

The clustering model was built using:

K-Means algorithm
Optimal number of clusters selected based on evaluation methods
Visualization

To visualize high-dimensional data, Principal Component Analysis (PCA) was applied.

### Key Visualizations:

- Elbow Curve
- Cluster Distribution (2D PCA projection)
- Cluster separation and density
- Results & Insights
- The dataset was successfully grouped into distinct clusters
- Each cluster represents a group with similar characteristics
- Clear separation between clusters indicates effective segmentation

### Interpretation Example:
- Cluster 0 → High-value group
- Cluster 1 → regular group
- Cluster 2 → Low engagement group

### Challenges Faced
- Handling categorical variables correctly
- Choosing the optimal number of clusters
- Ensuring proper scaling of features
##### Key Takeaways
- K-Means is effective for segmentation when data is properly prepared
- Feature scaling is critical for clustering performance
- PCA helps simplify visualization of complex data

### Conclusion

This project demonstrates how unsupervised learning can uncover hidden patterns in data. The clustering results can be used for decision-making such as customer segmentation and targeted strategies.

### 👨‍💻 Author

Muhammed Abdullahi
Data Science Intern @ Codvedat Technologies