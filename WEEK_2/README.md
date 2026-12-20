# WEEK 2: CUSTOMER CHURN PREDICTION USING LOGISTIC REGRESSION

---

## PROJECT OVERVIEW

This project focuses on predicting customer churn using the Telco Customer Churn Dataset. It uses Python, Pandas, NumPy, Matplotlib, and Scikit-learn to build and evaluate a Logistic Regression model.

The project examines customer details such as Tenure, Monthly Charges, Total Charges, Contract, and Internet Service to predict whether a customer will leave the company or continue using its services. It includes dataset exploration, data preprocessing, model training, churn prediction, performance evaluation, and visualization.

---

## OBJECTIVES

- Load and explore the Telco Customer Churn dataset.
- Inspect the dataset using `head()`, `tail()`, `shape`, `columns`, and `dtypes`.
- Analyze the distribution of customer churn.
- Select Tenure, Monthly Charges, Total Charges, Contract, and Internet Service as input features.
- Select Churn as the target variable.
- Handle missing values in the dataset.
- Convert categorical features into numerical values.
- Split the dataset into training and testing sets.
- Build and train a Logistic Regression model.
- Predict customer churn as Yes or No.
- Evaluate model performance using Accuracy and Confusion Matrix.
- Visualize actual and predicted churn values.
- Predict churn for a new customer.

---

## TECHNOLOGIES USED

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Logistic Regression

---

## DATASET DETAILS

**Dataset Name:** Telco Customer Churn

**Dataset Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn

### KEY ATTRIBUTES

- **Tenure:** Number of months the customer has stayed with the company.
- **MonthlyCharges:** Monthly amount charged to the customer.
- **TotalCharges:** Total amount charged to the customer.
- **Contract:** Type of contract selected by the customer.
- **InternetService:** Type of internet service used by the customer.
- **Churn:** Indicates whether the customer left the company (Yes or No).

---

## PROJECT WORKFLOW

### STEP 1: IMPORT LIBRARIES AND LOAD DATASET

Imported the required Python libraries, including Pandas, NumPy, Matplotlib, and Scikit-learn.

Loaded the Telco Customer Churn dataset using Pandas.

Inspected the dataset using `head()`, `tail()`, `shape`, `columns`, and `dtypes`.

The dataset contains 7,043 rows and 21 columns.

### STEP 2: EXPLORATORY DATA ANALYSIS (EDA)

Performed basic exploratory data analysis to understand the dataset.

- Checked dataset information and data types.
- Examined missing values.
- Analyzed the distribution of customer churn.
- Created a bar chart to visualize the number of customers in each churn category.

**Churn Distribution:**

| Churn Category | Number of Customers |
|---|---:|
| No | 5,174 |
| Yes | 1,869 |

### STEP 3: SELECT INPUT AND TARGET VARIABLES

Selected five input features to predict customer churn.

**Input Features (X):**
- Tenure
- MonthlyCharges
- TotalCharges
- Contract
- InternetService

**Target Variable (y):**
- Churn

### STEP 4: DATA PREPROCESSING

Converted the TotalCharges column into numerical format using `pd.to_numeric()`.

Handled missing values using:
- Median imputation for numerical features.
- Mode imputation for categorical features.

Applied One-Hot Encoding using `pd.get_dummies()` to convert Contract and InternetService into numerical columns.

Checked the preprocessed dataset to confirm that no missing values remained.

### STEP 5: SPLIT THE DATASET

Split the dataset into training and testing sets using `train_test_split()`.

- Training Data: 80%
- Testing Data: 20%
- Random State: 42

**Dataset Splitting Results:**

| Dataset | Shape |
|---|---:|
| Training Data | (5634, 9) |
| Testing Data | (1409, 9) |

### STEP 6: BUILD AND TRAIN THE MODEL

Created a Logistic Regression model using Scikit-learn.

Used `LogisticRegression(max_iter=1000)` to build the model and trained it using the training dataset with `fit()`.

### STEP 7: PREDICT CUSTOMER CHURN

Used the trained model to predict customer churn from the testing dataset using `predict()`.

The predictions indicate whether customers will leave the company (Yes) or continue using its services (No).

Compared the actual and predicted churn results.

### STEP 8: EVALUATE MODEL PERFORMANCE

Evaluated the Logistic Regression model using Accuracy and Confusion Matrix.

The model achieved an accuracy of approximately 80.41% on the testing dataset.

### STEP 9: DATA VISUALIZATION

Created visualizations to understand customer churn and model predictions.

- Customer Churn Distribution.
- Actual vs Predicted Customer Churn.

### STEP 10: NEW CUSTOMER PREDICTION

Provided new customer details and used the trained Logistic Regression model to predict whether the customer would leave the company.

---

## WORKFLOW DIAGRAM

```mermaid
flowchart TD
    A[LOAD DATASET] --> B[DATA INSPECTION]
    B --> C[EXPLORATORY DATA ANALYSIS]
    C --> D[SELECT INPUT FEATURES]
    D --> E[SELECT CHURN AS TARGET]
    E --> F[DATA PREPROCESSING]
    F --> G[ENCODE CATEGORICAL DATA]
    G --> H[TRAIN TEST SPLIT]
    H --> I[BUILD LOGISTIC REGRESSION MODEL]
    I --> J[MODEL TRAINING]
    J --> K[CHURN PREDICTION]
    K --> L[MODEL EVALUATION]
    L --> M[DATA VISUALIZATION]
    M --> N[NEW CUSTOMER PREDICTION]
```

---

## MODEL DEVELOPMENT

**Logistic Regression Model**
- Input Features: Tenure, MonthlyCharges, TotalCharges, Contract, and InternetService.
- Target Variable: Churn.
- Algorithm: Logistic Regression.

**Data Preprocessing:**
- Numerical Conversion: TotalCharges converted into numeric format.
- Missing Values: Median and Mode Imputation.
- Categorical Encoding: One-Hot Encoding.

**Dataset Splitting:**
- Training Data: 80%
- Testing Data: 20%
- Random State: 42

**Model Configuration:**
- Maximum Iterations: 1000

---

## MODEL EVALUATION RESULTS

### LOGISTIC REGRESSION MODEL

| Evaluation Metric | Actual Result |
|---|---:|
| Accuracy | 0.8041163946 |
| Accuracy Percentage | 80.41% |

### CONFUSION MATRIX

| Actual / Predicted | No | Yes |
|---|---:|---:|
| No | 938 | 98 |
| Yes | 178 | 195 |

### EVALUATION SUMMARY

- **Accuracy:** Measures the percentage of correctly predicted customer churn results.
- **Confusion Matrix:** Shows the number of correct and incorrect predictions for both churn categories.

---

## NEW CUSTOMER PREDICTION

The trained Logistic Regression model was used to predict customer churn for the following new customer details:

| Customer Attribute | Input Value |
|---|---:|
| Tenure | 12 |
| MonthlyCharges | 70 |
| TotalCharges | 840 |
| Contract | Month-to-month |
| InternetService | Fiber optic |
| Predicted Churn | Yes |

**Prediction Result:** Customer will leave the company.

---

## DATA VISUALIZATIONS

### CUSTOMER CHURN DISTRIBUTION

A bar chart represents the number of customers who continued using the service and the number of customers who left the company.

<img width="586" height="469" alt="image" src="https://github.com/user-attachments/assets/9073d5c1-82f3-487d-8ca7-40796df3285c" />


### ACTUAL VS PREDICTED CUSTOMER CHURN

A scatter plot compares actual customer churn values with the predicted churn values generated by the Logistic Regression model.
<img width="562" height="453" alt="image" src="https://github.com/user-attachments/assets/7c0d2500-5c37-4ddd-babc-6ec7ae6e444e" />

---

## KEY ANALYSIS

- Explored the Telco Customer Churn dataset.
- Identified 7,043 customer records and 21 columns.
- Analyzed the distribution of Churn categories.
- Selected five input features for prediction.
- Used Churn as the target variable.
- Handled missing values using Median and Mode.
- Converted categorical features using One-Hot Encoding.
- Developed a Logistic Regression model.
- Generated customer churn predictions.
- Evaluated the model using Accuracy and Confusion Matrix.
- Tested the model with new customer details.

---

## KEY OUTCOMES

- Successfully loaded and explored the dataset.
- Performed Exploratory Data Analysis (EDA).
- Completed data preprocessing and categorical encoding.
- Implemented a Logistic Regression model.
- Performed training and testing using an 80:20 split.
- Generated customer churn predictions.
- Achieved an accuracy of 80.41%.
- Evaluated model predictions using a Confusion Matrix.
- Created customer churn visualizations.
- Predicted churn for a new customer.

---

## CONCLUSION

This project demonstrates the implementation of a Logistic Regression model for customer churn prediction using the Telco Customer Churn Dataset.

The model achieved an accuracy of 80.41% on the testing data. It predicts whether a customer will leave the company or continue using its services based on selected customer attributes.

The project provides practical experience in dataset exploration, Exploratory Data Analysis, data preprocessing, categorical encoding, machine learning model development, prediction, evaluation, and visualization using Python and Scikit-learn.

---
