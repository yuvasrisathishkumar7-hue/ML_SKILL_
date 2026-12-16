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
