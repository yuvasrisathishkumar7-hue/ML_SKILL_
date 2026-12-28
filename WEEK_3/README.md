# WEEK 3: CUSTOMER SEGMENTATION USING K-MEANS CLUSTERING

---

## PROJECT OVERVIEW

This project focuses on grouping customers based on their annual income and spending behaviour using the Mall Customer Segmentation Dataset. It uses Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn to perform customer segmentation using the K-Means Clustering algorithm.

The project examines customer details such as Annual Income and Spending Score to identify different customer groups. It includes dataset exploration, Exploratory Data Analysis, feature selection, feature scaling, model training, customer segmentation, performance evaluation, and visualization.

---

## OBJECTIVES

- Load and explore the Mall Customer Segmentation dataset.
- Inspect the dataset using `head()`, `shape`, `info()`, and `describe()`.
- Check missing values and duplicate records.
- Analyze Annual Income and Spending Score distributions.
- Visualize feature distributions using histograms and box plots.
- Select Annual Income and Spending Score as input features.
- Apply feature scaling using StandardScaler.
- Identify the optimal number of clusters using the Elbow Method.
- Build and train a K-Means Clustering model.
- Group customers into different clusters.
- Visualize customer groups using a scatter plot.
- Evaluate clustering performance using Silhouette Score.
- Interpret customer groups based on income and spending behaviour.

---

## TECHNOLOGIES USED

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- K-Means Clustering
- StandardScaler

---

## DATASET DETAILS

**Dataset Name:** Mall Customer Segmentation Data

**Dataset Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

### KEY ATTRIBUTES

- **CustomerID:** Unique identification number of each customer.
- **Gender:** Gender of the customer.
- **Age:** Age of the customer.
- **Annual Income (k$):** Annual income of the customer in thousand dollars.
- **Spending Score (1-100):** Spending score assigned to the customer based on purchasing behaviour.

---

## PROJECT WORKFLOW

### STEP 1: IMPORT LIBRARIES AND LOAD DATASET

Imported the required Python libraries, including Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn.

Loaded the Mall Customer Segmentation dataset using Pandas.

Inspected the dataset using `head()` and `info()`.

The dataset contains 200 rows and 5 columns.

### STEP 2: EXPLORATORY DATA ANALYSIS (EDA)

Performed basic exploratory data analysis to understand the dataset.

- Checked the dataset shape and information.
- Examined missing values.
- Checked duplicate records.
- Analyzed descriptive statistics.
- Analyzed Annual Income and Spending Score distributions.
- Created histograms to understand feature distributions.
- Created box plots to examine the spread of values and identify possible outliers.

### STEP 3: SELECT INPUT FEATURES

Selected two input features to group customers based on income and spending behaviour.

**Input Features (X):**
- Annual Income (k$)
- Spending Score (1-100)

No target variable is required because K-Means is an unsupervised learning algorithm.

### STEP 4: FEATURE SCALING

Applied StandardScaler to standardize the selected input features.

Feature scaling brings both features to a similar scale and helps the K-Means algorithm calculate distances effectively.

### STEP 5: ELBOW METHOD

Used the Elbow Method to identify the suitable number of clusters.

Calculated Within-Cluster Sum of Squares (WCSS) for different values of K from 1 to 10.

Created an Elbow Method graph to identify the point where the decrease in WCSS becomes less significant.

Based on the Elbow Method, selected 5 clusters for customer segmentation.

### STEP 6: BUILD AND TRAIN THE MODEL

Created a K-Means Clustering model using Scikit-learn.

Used `KMeans(n_clusters=5, random_state=42, n_init=10)` to build the model.

Trained the model using the scaled input features with `fit()`.

### STEP 7: ASSIGN CUSTOMER CLUSTERS

Used the trained K-Means model to assign customers to their respective clusters.

Stored the cluster labels in a new column named `Cluster`.

The customers were grouped into five different clusters based on their annual income and spending score.

### STEP 8: VISUALIZE CUSTOMER SEGMENTS

Created a scatter plot to visualize the five customer groups.

Used different colours to represent each cluster.

Displayed the cluster centroids using red X markers to show the centre of each customer group.

### STEP 9: EVALUATE CLUSTERING PERFORMANCE

Evaluated the clustering model using Silhouette Score.

The model achieved a Silhouette Score of approximately 0.5547.

The score indicates a reasonable separation between the customer clusters.

### STEP 10: CUSTOMER SEGMENT INTERPRETATION

Analyzed the average annual income and spending score of each cluster.

Identified five customer segments:

- Cluster 0 – Average Income and Average Spending.
- Cluster 1 – High Income and High Spending.
- Cluster 2 – Low Income and High Spending.
- Cluster 3 – High Income and Low Spending.
- Cluster 4 – Low Income and Low Spending.

---

## WORKFLOW DIAGRAM

```mermaid
flowchart TD
    A[LOAD DATASET] --> B[DATA INSPECTION]
    B --> C[EXPLORATORY DATA ANALYSIS]
    C --> D[SELECT INPUT FEATURES]
    D --> E[FEATURE SCALING]
    E --> F[ELBOW METHOD]
    F --> G[SELECT NUMBER OF CLUSTERS]
    G --> H[BUILD K-MEANS MODEL]
    H --> I[MODEL TRAINING]
    I --> J[ASSIGN CUSTOMER CLUSTERS]
    J --> K[DATA VISUALIZATION]
    K --> L[MODEL EVALUATION]
    L --> M[CUSTOMER SEGMENT INTERPRETATION]
```

---

## MODEL DEVELOPMENT

**K-Means Clustering Model**

- Input Features: Annual Income and Spending Score.
- Algorithm: K-Means Clustering.
- Number of Clusters: 5.
- Random State: 42.
- Number of Initializations: 10.

**Feature Scaling:**
- Scaling Method: StandardScaler.
- Applied scaling to Annual Income and Spending Score.

**Cluster Selection:**
- Method: Elbow Method.
- WCSS: Calculated for K values from 1 to 10.
- Selected Clusters: 5.

---

## MODEL EVALUATION RESULTS

### K-MEANS CLUSTERING MODEL

| Evaluation Metric | Actual Result |
|---|---:|
| Number of Clusters | 5 |
| Silhouette Score | 0.5547 |

### SILHOUETTE SCORE ANALYSIS

- **Silhouette Score:** Measures how well customers are grouped within their clusters and how clearly the clusters are separated.
- A higher Silhouette Score indicates better-defined clusters.
- The obtained score of 0.5547 indicates reasonable customer grouping.

---

## CUSTOMER SEGMENTATION RESULTS

The K-Means model grouped customers into five different segments based on their average annual income and spending score.

| Cluster | Average Annual Income (k$) | Average Spending Score | Number of Customers |
|---|---:|---:|---:|
| 0 | 55.30 | 49.52 | 81 |
| 1 | 86.54 | 82.13 | 39 |
| 2 | 25.73 | 79.36 | 22 |
| 3 | 88.20 | 17.11 | 35 |
| 4 | 26.30 | 20.91 | 23 |

### CUSTOMER GROUP INTERPRETATION

| Cluster | Customer Segment |
|---|---|
| Cluster 0 | Average Income and Average Spending |
| Cluster 1 | High Income and High Spending |
| Cluster 2 | Low Income and High Spending |
| Cluster 3 | High Income and Low Spending |
| Cluster 4 | Low Income and Low Spending |

---

## DATA VISUALIZATIONS

### ANNUAL INCOME DISTRIBUTION

A histogram represents the distribution of customers based on their annual income.

<img width="721" height="524" alt="image" src="https://github.com/user-attachments/assets/90b92fec-57df-4d9e-a907-6d3eeb4a96f0" />


---


### SPENDING SCORE DISTRIBUTION

A histogram represents the distribution of customers based on their spending scores.

<img width="696" height="518" alt="image" src="https://github.com/user-attachments/assets/f30bff2f-ce5c-4564-9227-d8c4b42c0d0d" />


---


### ANNUAL INCOME AND SPENDING SCORE BOX PLOT

Box plots represent the spread of annual income and spending score values and help identify possible outliers.

<img width="1133" height="542" alt="image" src="https://github.com/user-attachments/assets/0c86a73f-ae39-485f-bdf4-a72af569714c" />


---


### ELBOW METHOD

An Elbow Method graph represents the WCSS values for different numbers of clusters and helps identify the suitable number of clusters.

<img width="797" height="508" alt="image" src="https://github.com/user-attachments/assets/762a13cf-6cfb-406d-afb9-71adcfe31c3d" />


---



### CUSTOMER SEGMENTATION USING K-MEANS

A scatter plot represents the five customer groups using different colours. Red X markers indicate the cluster centroids.


<img width="910" height="599" alt="image" src="https://github.com/user-attachments/assets/f1d30702-3d94-42a6-81e1-d7955278a903" />


---

## KEY ANALYSIS

- Explored the Mall Customer Segmentation dataset.
- Identified 200 customer records and 5 columns.
- Checked missing values and duplicate records.
- Analyzed Annual Income and Spending Score.
- Created histograms and box plots.
- Selected two input features for clustering.
- Applied StandardScaler for feature scaling.
- Used the Elbow Method to identify the suitable number of clusters.
- Developed a K-Means Clustering model.
- Grouped customers into five clusters.
- Visualized customer groups and centroids.
- Evaluated clustering using Silhouette Score.
- Interpreted the five customer segments.

---

## KEY OUTCOMES

- Successfully loaded and explored the dataset.
- Performed Exploratory Data Analysis (EDA).
- Completed feature selection and feature scaling.
- Identified five clusters using the Elbow Method.
- Implemented the K-Means Clustering algorithm.
- Grouped customers based on income and spending behaviour.
- Visualized customer groups using a scatter plot.
- Displayed cluster centroids.
- Achieved a Silhouette Score of 0.5547.
- Identified and interpreted five customer segments.

---

## CONCLUSION

This project demonstrates the implementation of the K-Means Clustering algorithm for customer segmentation using the Mall Customer Segmentation Dataset.

Five customer groups were identified based on annual income and spending score using the Elbow Method. The model achieved a Silhouette Score of 0.5547, indicating reasonable clustering performance.

The project provides practical experience in dataset exploration, Exploratory Data Analysis, feature selection, feature scaling, unsupervised machine learning, customer segmentation, model evaluation, and data visualization using Python and Scikit-learn.

---
