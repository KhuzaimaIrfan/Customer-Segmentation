# Customer-Segmentation

# 🧾 Customer Segmentation using K-Means Clustering

# 1. Project Title & Overview

This project implements Customer Segmentation using the K-Means clustering algorithm, a foundational technique in unsupervised machine learning. By analyzing a mall's customer data, the model segments individuals into distinct groups based primarily on their Annual Income and Spending Score. This work is critical for retail strategy, enabling businesses to move from generalized marketing to precise, high-impact targeted campaigns, thereby optimizing resource allocation and maximizing return on investment.

# 2. Problem Statement

Retail environments, such as shopping malls, collect vast amounts of data but often fail to translate this data into actionable business intelligence. The core problem is the inefficiency of a "one-size-fits-all" marketing approach. This project addresses the need to answer the question: How can a retail organization systematically group its diverse customer base into distinct, statistically defined segments to facilitate the development of personalized marketing, service, and product strategies?

# 3. Objectives

The primary goals of this analysis were:

Exploratory Data Analysis (EDA): Clean, inspect, and prepare the raw customer dataset.

Optimal Cluster Determination: Systematically use the Elbow Method to identify the most robust and actionable number of clusters ($k$).

Model Application: Apply the K-Means algorithm with the optimal $k$ value to segment customers based on selected features.

Visualization & Interpretation: Clearly visualize the final clusters in a 2D space to interpret the behavioral and financial characteristics of each customer segment.

# 4. Dataset Description

Attribute

Details

Source

Mall Customer Dataset (Mall_Customers.csv)

Samples

200 data points (customers)

Features

# 5 features: CustomerID, Gender, Age, Annual Income (k$), Spending Score (1-100)

Preprocessing

<ul><li>No missing values were detected, confirming data completeness.</li><li>The categorical Gender feature was encoded into numerical format (Male=1, Female=0).</li><li>Clustering was performed exclusively on Annual Income (k$) and Spending Score (1-100) to focus on financial behavior.</li></ul>

# 5. Methodology / Approach

Data Preprocessing

The analysis focused on transforming the raw data into a format suitable for clustering. This involved the initial encoding of Gender, followed by the critical step of selecting the two most relevant features—Income and Spending Score—to define the geometric space for segmentation.

Model Used: K-Means Clustering

K-Means was selected as the unsupervised learning model due to its efficiency and interpretability for clearly defined, spherical clusters.

Training, Testing, and Evaluation Strategy

WCSS Calculation: The Within-Cluster Sum of Squares (WCSS) was calculated for $k$ values ranging from 1 to 10. WCSS measures the distance between data points and their assigned cluster centroid.

Elbow Method: The WCSS values were plotted against $k$ (the number of clusters). The point where the rate of decrease in WCSS sharply changes—the "elbow"—was chosen as the optimal $k$.

Model Training: The Elbow Method indicated $k=5$ as the optimal number of clusters. The final K-Means model was instantiated with n_clusters=5 and init='k-means++' (to avoid random initialization traps).

Cluster Assignment: The model was fit to the data, and the resulting cluster labels were added back to the original DataFrame for analysis and visualization.

# 6. Results & Evaluation

Key Performance Metric

For unsupervised learning, the Elbow Method serves as the primary evaluation metric for model structure.

Optimal $k$ Value: The WCSS plot analysis confirmed that 5 is the most effective number of segments for this dataset, offering the best balance between maximizing within-cluster similarity and minimizing model complexity.

Cluster Interpretation (Visualization)

The resulting scatter plot visually confirms the separation into five distinct, actionable segments, defined by the relationship between income and spending:

Cluster 1 (Careful): Low Income, Low Spending.

Cluster 2 (Standard): Mid Income, Mid Spending.

Cluster 3 (Target): High Income, High Spending. (The ideal group for loyalty programs.)

Cluster 4 (Spendthrift): Low Income, High Spending.

Cluster 5 (Sensible): High Income, Low Spending. (A potential growth segment if motivated.)

# 7. Technologies Used

Category

Technology / Library

Language

Python 3.x

Data Manipulation

Pandas, NumPy

Visualization

Matplotlib, Seaborn

Modeling

Scikit-learn (sklearn.cluster.KMeans)

# 8. How to Run the Project

To replicate and run this analysis:

Prerequisites

Ensure you have a working Python 3 environment.

# # Install the necessary libraries
pip install pandas numpy matplotlib seaborn scikit-learn


Execution Guide

Place the Mall_Customers.csv file in the same directory as the Jupyter Notebook or update the file path in the code.

Open the Customer_Segmentation.ipynb file in a Jupyter environment (Jupyter Lab, VS Code, or Google Colab).

Execute all cells sequentially. The final visualization and cluster interpretation will be displayed in the notebook outputs.

# 9. Conclusion

This project successfully applied K-Means clustering to segment the mall’s customer base into five meaningful groups. The segmentation provides immediate and tangible value, allowing the mall to replace generic campaigns with five distinct marketing strategies, each tailored to the financial behavior and spending capacity of a specific customer segment. This targeted approach is poised to drive higher conversion rates and greater customer lifetime value.
