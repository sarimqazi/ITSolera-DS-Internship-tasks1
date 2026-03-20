# Task 3: Predicting Insurance Claim Amounts

## Task Objective
The goal of this task is to build a predictive model to estimate **medical insurance claim amounts**. By analyzing factors such as age, BMI, sex, smoking status, and region, the model aims to predict the `charges` incurred by individuals.

## Approach
The project followed a regression modeling pipeline:

1.  **Data Loading & Inspection**:
    -   Loaded the insurance dataset (`insurance.csv`).
    -   Checked for missing values and reviewed the dataset structure.
2.  **Data Preprocessing**:
    -   **Data Cleaning**: Verified null values to ensure data quality.
    -   **Feature Encoding**: Converted categorical variables into numerical format for machine learning:
        -   Encoded binary variables like `sex` and `smoker`.
        -   Encoded multi-class variables like `region` and `children` (if treated as categorical).
3.  **Exploratory Analysis**:
    -   Examined statistical summaries to understand the distribution of charges and independent variables.
4.  **Model Training**:
    -   Selected **Linear Regression** as the predictive algorithm.
    -   Split data into features (X) and target (y).
    -   Trained the model on the processed dataset.
5.  **Evaluation**:
    -   Evaluated model performance using regression metrics:
        -   **MAE (Mean Absolute Error)**
        -   **RMSE (Root Mean Squared Error)**

## Results and Insights
-   **Predictive Capability**: The Linear Regression model successfully established a relationship between personal attributes and insurance charges.
-   **Key Drivers**: Analysis typically highlights that factors such as **smoking status** and **BMI** have a significant positive correlation with higher insurance charges.
-   **Model Performance**: The error metrics (MAE/RMSE) provided a baseline for accuracy, indicating how close the predicted charges were to the actual billed amounts on average.
