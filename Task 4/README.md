# Task 4: Credit Risk Prediction

## Task Objective
The primary objective of this task is to develop a machine learning model that automates the loan eligibility process. By analyzing customer details such as gender, marital status, education, income, and credit history, the model predicts whether a loan should be approved or rejected.

## Approach
The solution followed a structured data science pipeline:

1.  **Data Loading & Inspection**: 
    -   Loaded the dataset and performed an initial inspection of the schema and missing values.
2.  **Data Cleaning & Preprocessing**:
    -   **Missing Value Imputation**: Filled missing categorical values (Gender, Married, Dependents, Self_Employed, Credit_History) with the *mode* and numerical values (LoanAmount) with the *median*.
    -   **Encoding**: Converted the target variable (`Loan_Status`) to binary (1 for Yes, 0 for No) and applied One-Hot Encoding to other categorical features.
3.  **Exploratory Data Analysis (EDA)**:
    -   Visualized the distribution of loan amounts.
    -   Analyzed the relationship between applicant revenue/education and loan status using boxplots and countplots.
4.  **Model Training**:
    -   Split the dataset into training (80%) and testing (20%) sets.
    -   Implemented a **Logistic Regression** model for classification.

## Results and Insights
-   **Model Accuracy**: The Logistic Regression model achieved an accuracy of approximately **82.3%** on the test dataset.
-   **Key Findings**:
    -   **Education Matters**: Graduates show a higher likelihood of having their loans approved compared to non-graduates.
    -   **Income Factor**: There is a trend suggesting that applicants with higher income are more likely to be approved.
    -   **Loan Amount Distribution**: The majority of loan requests fall within the lower to medium range.
