# WEEK 4: ELECTRIC VEHICLE PRICE PREDICTION USING RIDGE REGRESSION

---

## PROJECT OVERVIEW

This project focuses on predicting electric vehicle prices using the Indian Electric Vehicle Dataset. It uses Python, Pandas, NumPy, Matplotlib, and Scikit-learn to analyze vehicle attributes and predict prices using the Ridge Regression algorithm.

The project examines vehicle details such as Brand, Model, Price, Range, Power, and Battery to understand the factors influencing electric vehicle prices. It includes dataset exploration, data preprocessing, categorical encoding, feature selection, feature scaling, model training, price prediction, performance evaluation, and visualization.

---

## OBJECTIVES

- Load and explore the Indian Electric Vehicle dataset.
- Inspect the dataset using `head()`, `tail()`, `shape`, `info()`, and `describe()`.
- Check missing values and duplicate records.
- Analyze vehicle attributes and price-related features.
- Encode categorical variables using One-Hot Encoding.
- Select relevant vehicle attributes as input features.
- Select Price as the target variable.
- Split the dataset into training and testing sets.
- Apply feature scaling using StandardScaler.
- Build and train a Ridge Regression model.
- Test different alpha values to identify the best model.
- Predict electric vehicle prices using the trained model.
- Evaluate model performance using MAE, RMSE, and R2 Score.
- Compare training and testing performance to understand overfitting.
- Visualize actual and predicted vehicle prices.

---

## TECHNOLOGIES USED

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Ridge Regression
- StandardScaler
- One-Hot Encoding

---

## DATASET DETAILS

**Dataset Name:** Indian Electric Vehicle Dataset

**Dataset File:** ev_car_India_dataset.csv

### KEY ATTRIBUTES

- **Brand:** Name of the electric vehicle manufacturer.
- **Model:** Name of the electric vehicle model.
- **Price:** Price of the electric vehicle.
- **Range:** Distance the vehicle can travel on a full charge.
- **Power:** Power capacity of the electric vehicle.
- **Battery:** Battery capacity of the electric vehicle.

---

## PROJECT WORKFLOW

### STEP 1: IMPORT LIBRARIES AND LOAD DATASET

Imported the required Python libraries, including Pandas, NumPy, Matplotlib, and Scikit-learn.

Loaded the Indian Electric Vehicle dataset using Pandas.

Inspected the dataset using `head()` and `tail()`.

The dataset contains 26 rows and 6 columns.

### STEP 2: DATASET EXPLORATION

Performed basic data exploration to understand the dataset.

- Checked the dataset shape and information.
- Examined column names and data types.
- Checked missing values.
- Checked duplicate records.
- Analyzed descriptive statistics.
- Explored vehicle attributes and price-related features.

### STEP 3: ENCODE CATEGORICAL VARIABLES

Converted categorical variables into numerical format using One-Hot Encoding.

Applied `pd.get_dummies()` with `drop_first=True` to encode Brand and Model columns.

This process makes categorical data suitable for machine learning.

### STEP 4: SELECT INPUT FEATURES

Selected the vehicle attributes as input features to predict electric vehicle prices.

**Input Features (X):**
- Brand
- Model
- Range
- Power
- Battery

**Target Variable (y):**
- Price

After One-Hot Encoding, the dataset contains 39 input features.

### STEP 5: TRAIN TEST SPLIT

Split the dataset into training and testing sets using `train_test_split()`.

- Training Data – 80%.
- Testing Data – 20%.
- Random State – 42.

The training data is used to build the model, while the testing data is used to evaluate its performance.

### STEP 6: FEATURE STANDARDIZATION

Applied StandardScaler to standardize the input features.

Used `fit_transform()` on training data and `transform()` on testing data.

Feature standardization brings the input features to a similar scale and helps Ridge Regression perform effectively.

### STEP 7: BUILD AND TRAIN THE MODEL

Created a Ridge Regression model using Scikit-learn.

Used `Ridge(alpha=1.0)` to build the initial model.

Trained the model using the standardized training data with `fit()`.

Displayed the model coefficients and intercept.

### STEP 8: VEHICLE PRICE PREDICTION

Used the trained Ridge Regression model to predict vehicle prices.

Generated predictions for both training and testing datasets using `predict()`.

Displayed the first five predicted vehicle prices.

### STEP 9: EVALUATE MODEL PERFORMANCE

Evaluated the training model using the following metrics:

- Mean Absolute Error (MAE).
- Root Mean Squared Error (RMSE).
- R2 Score.

The training model achieved an R2 Score of approximately 0.9994.

### STEP 10: ALPHA COMPARISON

Tested different alpha values to understand the effect of regularization on model performance.

Used the following alpha values:

- 0.01
- 0.1
- 1
- 10
- 100

Calculated MAE, RMSE, and R2 Score for each alpha value.

Compared the results to identify the best regularization parameter.

The best alpha value was identified as 0.1 based on the lowest testing RMSE.

### STEP 11: DATA VISUALIZATION

Created different visualizations to understand model performance.

- Alpha vs R2 Score.
- Alpha vs RMSE.
- Alpha vs MAE.
- Actual Price vs Predicted Price.

These visualizations help analyze the effect of alpha values and compare actual and predicted vehicle prices.

---

## WORKFLOW DIAGRAM

```mermaid
flowchart TD
    A[LOAD DATASET] --> B[DATA INSPECTION]
    B --> C[DATASET EXPLORATION]
    C --> D[CHECK MISSING VALUES]
    D --> E[ENCODE CATEGORICAL VARIABLES]
    E --> F[SELECT INPUT FEATURES]
    F --> G[SELECT PRICE AS TARGET]
    G --> H[TRAIN TEST SPLIT]
    H --> I[FEATURE STANDARDIZATION]
    I --> J[BUILD RIDGE REGRESSION MODEL]
    J --> K[MODEL TRAINING]
    K --> L[VEHICLE PRICE PREDICTION]
    L --> M[TEST DIFFERENT ALPHA VALUES]
    M --> N[MODEL EVALUATION]
    N --> O[DATA VISUALIZATION]
```

---

## MODEL DEVELOPMENT

**Ridge Regression Model**

- Input Features: Brand, Model, Range, Power, and Battery.
- Target Variable: Price.
- Algorithm: Ridge Regression.
- Initial Alpha: 1.0.
- Best Alpha: 0.1.

**Data Preprocessing:**
- Missing Values: No missing values found.
- Duplicate Records: No duplicate records found.
- Categorical Encoding: One-Hot Encoding.
- Feature Scaling: StandardScaler.

**Dataset Splitting:**
- Training Data: 80%.
- Testing Data: 20%.
- Random State: 42.

**Alpha Comparison:**
- Alpha Values: 0.01, 0.1, 1, 10, 100.
- Evaluation Metrics: MAE, RMSE, and R2 Score.
- Best Alpha: 0.1.

---

## MODEL EVALUATION RESULTS

### RIDGE REGRESSION MODEL

| Evaluation Metric | Actual Result |
|---|---:|
| Best Alpha | 0.1 |
| MAE | 11.3096 |
| RMSE | 14.9457 |
| R2 Score | 0.5745 |

### TRAINING PERFORMANCE

| Evaluation Metric | Training Result |
|---|---:|
| MAE | 0.3741 |
| RMSE | 0.4896 |
| R2 Score | 0.9994 |

### ALPHA COMPARISON RESULTS

| Alpha | MAE | RMSE | R2 Score |
|---:|---:|---:|---:|
| 0.01 | 11.3233 | 14.9460 | 0.5745 |
| 0.1 | 11.3096 | 14.9457 | 0.5745 |
| 1 | 11.1864 | 14.9538 | 0.5740 |
| 10 | 11.2952 | 15.3464 | 0.5514 |
| 100 | 16.3202 | 18.8769 | 0.3212 |

### PERFORMANCE ANALYSIS

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted vehicle prices.
- **Root Mean Squared Error (RMSE):** Measures prediction errors by giving more importance to larger errors.
- **R2 Score:** Measures how well the model explains variations in vehicle prices.
- The best alpha value is 0.1 based on the lowest RMSE.
- Higher alpha values increase regularization and can reduce model complexity.
- The difference between training and testing scores indicates a possible overfitting issue.

---

## DATA VISUALIZATIONS

### ALPHA VS R2 SCORE

A line plot represents the R2 Score for different alpha values and helps identify the effect of regularization on model performance.

<img width="724" height="499" alt="image" src="https://github.com/user-attachments/assets/3fc8b893-ce59-46af-b4e2-ac6887124608" />

---



### ALPHA VS RMSE

A line plot represents the RMSE values for different alpha values to compare prediction errors.

<img width="656" height="497" alt="image" src="https://github.com/user-attachments/assets/2b8e1d57-0fe0-4b8d-9dae-eea43056290d" />

---


### ALPHA VS MAE

A line plot represents the MAE values for different alpha values to understand the average prediction error.

<img width="669" height="513" alt="image" src="https://github.com/user-attachments/assets/47f95baa-3435-490f-a3ea-d32ba367cce5" />



---


### ACTUAL PRICE VS PREDICTED PRICE

A scatter plot compares actual electric vehicle prices with predicted prices to understand the prediction performance of the Ridge Regression model.

<img width="656" height="500" alt="image" src="https://github.com/user-attachments/assets/2df97bab-5968-48df-8903-00a665073771" />


---

## KEY ANALYSIS

- Explored the Indian Electric Vehicle dataset.
- Identified 26 vehicle records and 6 original columns.
- Checked missing values and duplicate records.
- Analyzed vehicle attributes and price-related features.
- Encoded categorical variables using One-Hot Encoding.
- Selected relevant input features and target variable.
- Applied StandardScaler for feature standardization.
- Split the dataset into training and testing sets.
- Developed a Ridge Regression model.
- Predicted electric vehicle prices.
- Tested five different alpha values.
- Compared model performance using MAE, RMSE, and R2 Score.
- Identified 0.1 as the best alpha value based on RMSE.
- Visualized alpha comparison and actual versus predicted prices.

---

## KEY OUTCOMES

- Successfully loaded and explored the electric vehicle dataset.
- Performed data inspection and preprocessing.
- Completed categorical encoding and feature selection.
- Applied feature standardization using StandardScaler.
- Implemented the Ridge Regression algorithm.
- Predicted electric vehicle prices using selected attributes.
- Tested five different regularization parameters.
- Compared training and testing performance.
- Achieved a testing R2 Score of 0.5745.
- Identified 0.1 as the best alpha value based on RMSE.
- Analyzed the effect of regularization on model performance.

---

## CONCLUSION

This project demonstrates the implementation of the Ridge Regression algorithm for electric vehicle price prediction using the Indian Electric Vehicle Dataset.

Different alpha values were tested to understand the effect of regularization on model performance. The model achieved a testing R2 Score of 0.5745 with an alpha value of 0.1. The comparison between training and testing results indicates a difference in prediction performance.

The project provides practical experience in dataset exploration, data preprocessing, categorical encoding, feature selection, feature standardization, regression modelling, price prediction, model evaluation, and data visualization using Python and Scikit-learn.

---
