# WEEK 1: SALES PREDICTION USING SIMPLE LINEAR REGRESSION

---

## DESCRIPTION

This project focuses on predicting sales using Linear Regression with the Superstore Dataset. Python, Pandas, NumPy, Matplotlib, and Scikit-learn are used to load and analyze the dataset, train machine learning models, make predictions, and evaluate model performance.

Two separate models are developed using Quantity and Discount as input features to predict Sales.

---

## OBJECTIVES

- Load the Superstore dataset using Pandas.
- Inspect the dataset using `head()`, `shape`, `columns`, and `dtypes`.
- Select Quantity and Discount as separate input features.
- Select Sales as the target variable.
- Split the dataset into training and testing sets.
- Build and train two Linear Regression models.
- Predict sales values using both models.
- Evaluate model performance using Mean Absolute Error (MAE) and R2 Score.
- Visualize actual and predicted sales values.
- Predict sales for new input values.

---

## WORKFLOW

```mermaid
flowchart TD
    A[LOAD DATASET] --> B[DATA INSPECTION]
    B --> C[SELECT INPUT FEATURES]
    C --> D[SELECT SALES AS TARGET]
    D --> E[TRAIN TEST SPLIT]
    E --> F[BUILD LINEAR REGRESSION MODELS]
    F --> G[MODEL TRAINING]
    G --> H[SALES PREDICTION]
    H --> I[MODEL EVALUATION]
    I --> J[DATA VISUALIZATION]
    J --> K[NEW SALES PREDICTION]
```

---

## MODEL DEVELOPMENT

**Model 1: Quantity vs Sales**
- Input Feature (X) – Quantity
- Target Variable (y) – Sales
- Algorithm – Linear Regression

**Model 2: Discount vs Sales**
- Input Feature (X) – Discount
- Target Variable (y) – Sales
- Algorithm – Linear Regression

**Dataset Splitting:**
- Training Data – 80%
- Testing Data – 20%
- Random State – 42

---

## MODEL EVALUATION

The models are evaluated using the following metrics:

- **Mean Absolute Error (MAE)** – Measures the average absolute difference between actual and predicted sales.
- **R2 Score** – Measures how well the model explains variations in sales.
- **Slope (Coefficient)** – Represents the relationship between the input feature and predicted sales.
- **Intercept** – Represents the constant value of the regression equation.

### Model Results

| Evaluation | Quantity Model | Discount Model |
|---|---:|---:|
| MAE | 274.3678 | 286.2348 |
| R2 Score | 0.0387 | -0.0034 |

---

## VISUALIZATIONS

- Actual vs Predicted Sales – Quantity Model.
- Actual vs Predicted Sales – Discount Model.

---

## NEW SALES PREDICTION

- Quantity = 5 → Predicted Sales = 290.42
- Discount = 0.2 → Predicted Sales = 220.16

---

## CONCLUSION

Two separate Linear Regression models were developed to predict sales using Quantity and Discount.

Based on the evaluation results, the Quantity model performs slightly better than the Discount model. However, both models have low R2 scores, indicating that these individual features have limited predictive power for sales.

The project provides practical experience in data analysis, model training, prediction, evaluation, and visualization using Python and Scikit-learn.






---



# WEEK 2: CUSTOMER CHURN PREDICTION USING LOGISTIC REGRESSION

---

## DESCRIPTION

This project focuses on predicting customer churn using Logistic Regression with the Telco Customer Churn Dataset. Python, Pandas, NumPy, Matplotlib, and Scikit-learn are used to load and analyze the dataset, preprocess the data, train a machine learning model, make predictions, and evaluate model performance.

The model uses Tenure, Monthly Charges, Total Charges, Contract, and Internet Service as input features to predict whether a customer will leave the company or continue using its services.

---

## OBJECTIVES

- Load the Telco Customer Churn dataset using Pandas.
- Inspect the dataset using `head()`, `shape`, `columns`, and `dtypes`.
- Select Tenure, Monthly Charges, Total Charges, Contract, and Internet Service as input features.
- Select Churn as the target variable.
- Handle missing values in the dataset.
- Encode categorical features using One-Hot Encoding.
- Split the dataset into training and testing sets.
- Build and train a Logistic Regression model.
- Predict customer churn as Yes or No.
- Evaluate model performance using Accuracy and Confusion Matrix.
- Visualize actual and predicted churn values.
- Predict churn for a new customer.

---

## WORKFLOW

```mermaid
flowchart TD
    A[LOAD DATASET] --> B[DATA INSPECTION]
    B --> C[SELECT INPUT FEATURES]
    C --> D[SELECT CHURN AS TARGET]
    D --> E[HANDLE MISSING VALUES]
    E --> F[ENCODE CATEGORICAL DATA]
    F --> G[TRAIN TEST SPLIT]
    G --> H[BUILD LOGISTIC REGRESSION MODEL]
    H --> I[MODEL TRAINING]
    I --> J[CHURN PREDICTION]
    J --> K[MODEL EVALUATION]
    K --> L[DATA VISUALIZATION]
    L --> M[NEW CUSTOMER PREDICTION]
```

---

## MODEL DEVELOPMENT

**Logistic Regression Model**
- Input Features (X) – Tenure, Monthly Charges, Total Charges, Contract, and Internet Service.
- Target Variable (y) – Churn.
- Algorithm – Logistic Regression.

**Data Preprocessing:**
- Missing values – Handled using Median and Mode.
- Categorical Encoding – One-Hot Encoding.

**Dataset Splitting:**
- Training Data – 80%
- Testing Data – 20%
- Random State – 42

---

## MODEL EVALUATION

The model is evaluated using the following metrics:

- **Accuracy** – Measures the percentage of correctly predicted customer churn results.
- **Confusion Matrix** – Shows the number of correct and incorrect predictions for each class.

### Model Results

| Evaluation | Logistic Regression Model |
|---|---:|
| Accuracy | 0.8041 (80.41%) |

### Confusion Matrix

| Actual / Predicted | No | Yes |
|---|---:|---:|
| No | 938 | 98 |
| Yes | 178 | 195 |

---

## VISUALIZATIONS

- Actual vs Predicted Customer Churn.
- Confusion Matrix.

---

## NEW CUSTOMER PREDICTION

**New Customer Details:**
- Tenure = 12
- Monthly Charges = 70
- Total Charges = 840
- Contract = Month-to-month
- Internet Service = Fiber optic

**Prediction = Yes**

The customer is predicted to leave the company.

---

## CONCLUSION

A Logistic Regression model was developed to predict customer churn using the Telco Customer Churn Dataset.

The model achieved an accuracy of 80.41% on the testing data. It successfully predicts whether a customer will leave the company or continue using its services.

The project provides practical experience in data preprocessing, categorical encoding, model training, prediction, evaluation, and visualization using Python and Scikit-learn.


---


# WEEK 3: CUSTOMER SEGMENTATION USING K-MEANS CLUSTERING

---

## DESCRIPTION

This project focuses on grouping customers based on their annual income and spending behaviour using K-Means Clustering with the Mall Customer Segmentation Dataset. Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn are used to load and analyze the dataset, perform feature scaling, train the clustering model, and evaluate the results.

The K-Means algorithm is used to divide customers into five different groups based on their annual income and spending score.

---

## OBJECTIVES

- Load the Mall Customer Segmentation dataset using Pandas.
- Inspect the dataset using `head()`, `shape`, `info()`, and `describe()`.
- Check missing values and duplicate records.
- Analyze Annual Income and Spending Score distributions.
- Select Annual Income and Spending Score as input features.
- Apply feature scaling using StandardScaler.
- Identify the optimal number of clusters using the Elbow Method.
- Build and train the K-Means Clustering model.
- Group customers into five clusters.
- Visualize customer groups using a scatter plot.
- Evaluate the clustering model using Silhouette Score.
- Interpret the customer groups based on income and spending behaviour.

---

## WORKFLOW

```mermaid
flowchart TD
    A[LOAD DATASET] --> B[DATA INSPECTION]
    B --> C[EXPLORATORY DATA ANALYSIS]
    C --> D[SELECT INPUT FEATURES]
    D --> E[FEATURE SCALING]
    E --> F[ELBOW METHOD]
    F --> G[SELECT NUMBER OF CLUSTERS]
    G --> H[TRAIN K-MEANS MODEL]
    H --> I[ASSIGN CUSTOMER CLUSTERS]
    I --> J[DATA VISUALIZATION]
    J --> K[MODEL EVALUATION]
    K --> L[CUSTOMER SEGMENT INTERPRETATION]
```

---

## MODEL DEVELOPMENT

**Algorithm: K-Means Clustering**

- Dataset – Mall Customer Segmentation Data
- Input Features – Annual Income and Spending Score
- Feature Scaling – StandardScaler
- Clustering Algorithm – K-Means
- Number of Clusters – 5
- Random State – 42
- Optimal K – Identified using the Elbow Method

---

## MODEL EVALUATION

The clustering model is evaluated using the following method:

- **Silhouette Score** – Measures how well customers are grouped within their clusters and how separated the clusters are.

### Model Result

| Evaluation | Result |
|---|---:|
| Number of Clusters | 5 |
| Silhouette Score | 0.5547 |

---

## VISUALIZATIONS

- Annual Income Distribution – Histogram.
- Spending Score Distribution – Histogram.
- Annual Income and Spending Score – Box Plot.
- Elbow Method – Optimal Number of Clusters.
- Customer Segmentation – Scatter Plot with Centroids.

---

## CUSTOMER SEGMENT INTERPRETATION

- **Cluster 0** – Average Income and Average Spending.
- **Cluster 1** – High Income and High Spending.
- **Cluster 2** – Low Income and High Spending.
- **Cluster 3** – High Income and Low Spending.
- **Cluster 4** – Low Income and Low Spending.

---

## CONCLUSION

The K-Means Clustering algorithm was successfully implemented to group customers based on their annual income and spending behaviour. Five customer segments were identified using the Elbow Method. The Silhouette Score of 0.5547 indicates a reasonable clustering result. This segmentation helps understand different customer groups and their spending patterns.
