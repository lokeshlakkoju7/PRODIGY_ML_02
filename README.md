# PRODIGY_ML_02
# Customer Segmentation using K-Means Clustering

This project implements the K-Means clustering algorithm to group customers of a retail store based on their purchase behavior.

The main objective is to identify distinct customer segments, which can help businesses understand their customers better and make data-driven decisions.

## 📌 Problem Statement

Create a K-Means clustering model to segment customers based on features like:

- Annual Income
- Spending Score
- Purchase Behavior

This task is part of the Machine Learning Internship at Prodigy InfoTech.

## 🧠 Concept Used

### K-Means Clustering

K-Means is an unsupervised machine learning algorithm used to group similar data points into clusters.

:contentReference[oaicite:1]{index=1}

Where:

- \( k \) = Number of clusters  
- \( C_i \) = Set of points in cluster i  
- \( \mu_i \) = Centroid of cluster i  
- Objective: Minimize the distance between data points and their cluster centroids  

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🔄 Project Workflow

1. Import required libraries  
2. Load the dataset  
3. Data preprocessing and cleaning  
4. Feature selection  
5. Use Elbow Method to find optimal number of clusters  
6. Apply K-Means algorithm  
7. Visualize clusters  
8. Interpret customer segments  

## 📊 Visualization

- Scatter plots for customer segmentation  
- Elbow graph to determine optimal K value  

## 📈 Results

- Customers are grouped into different clusters based on spending habits  
- Helps identify:
  - High-value customers  
  - Average customers  
  - Low-spending customers  

## ▶️ How to Run

1. Clone the repository:
```bash
git clone https://github.com/lokeshlakkoju7/PRODIGY_ML_02.git
