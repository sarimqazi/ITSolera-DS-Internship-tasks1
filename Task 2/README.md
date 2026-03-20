# Task 2: Exploring and Visualizing a Simple Dataset

## Task Objective
The objective of this task is to explore and visualize the classic **Iris Dataset**. The project focuses on understanding the relationships between different features (Sepal Length, Sepal Width, etc.) and how they distinguish between different species of Iris flowers.

## Approach
The task involved exploratory data analysis (EDA) and visualization:

1.  **Data Loading**:
    -   Loaded the `Iris.csv` dataset using Pandas.
    -   Previewed the data (`.head()`) to identify columns like SepalLengthCm, SepalWidthCm, PetalLengthCm, PetalWidthCm, and Species.
2.  **Dataset Inspection**:
    -   **Dimensions**: Checked the shape of the dataframe.
    -   **Attributes**: Listed column names and examined data types.
    -   **Summary Stats**: Generated descriptive statistics to understand the range and distribution of measurements.
3.  **Visualization**:
    -   Created a **Scatter Plot** using `matplotlib` and `seaborn`.
    -   Plotted **Sepal Length** vs. **Sepal Width**.
    -   Color-coded points by **Species** to visualize clustering and separability between classes (Setosa, Versicolor, Virginica).

## Results and Insights
-   **Cluster Identification**: The visualization demonstrated that different Iris species form distinct clusters based on their sepal measurements.
-   **Data Distribution**: Summary statistics provided a clear view of the typical sizes for sepal and petal dimensions across the dataset.
-   **Visual Correlation**: The scatter plot highlighted that while some species distributions overlap, others (typically *Iris-setosa*) are linearly separable from the rest based on sepal geometry.


