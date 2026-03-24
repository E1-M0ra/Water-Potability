# Water Potability Prediction

## Overview
This project aims to develop a machine learning model to predict the potability of water based on various chemical and physical properties. Access to safe drinking water is a critical global health concern, and this model can assist in identifying water sources that are safe for consumption.

## Problem Statement
Contaminated water sources pose significant health risks. The goal is to build a robust machine learning model that can accurately classify water as potable or non-potable, leveraging a dataset of water quality parameters.

## Objectives
-   **Data Analysis**: Conduct thorough exploratory data analysis (EDA) to understand the distribution and relationships of water quality features.
-   **Missing Value Handling**: Implement effective strategies for imputing missing values in the dataset.
-   **Feature Engineering**: Create new, meaningful features that could enhance model performance.
-   **Model Training and Evaluation**: Train and compare the performance of multiple machine learning classification models to identify the best-performing one for water potability prediction.

## Dataset
The dataset used in this project is `water_potability.csv`. It contains various attributes related to water quality, including:
-   `ph`: pH of water (0 to 14)
-   `Hardness`: Capacity of water to precipitate soap in mg/L
-   `Solids`: Total dissolved solids in ppm
-   `Chloramines`: Amount of Chloramines in ppm
-   `Sulfate`: Amount of Sulfates in mg/L
-   `Conductivity`: Electrical conductivity of water in μS/cm
-   `Organic_carbon`: Amount of organic carbon in ppm
-   `Trihalomethanes`: Amount of Trihalomethanes in μg/L
-   `Turbidity`: Measure of light emitting property of water in NTU
-   `Potability`: Indicates if water is safe for human consumption (1) or not (0)

## Methodology
The project follows a standard machine learning pipeline:

1.  **Data Loading and Initial Inspection**: The `water_potability.csv` dataset is loaded using pandas. Initial checks include `df.head()`, `df.info()`, and `df.describe()` to understand the data structure, types, and basic statistics.
2.  **Exploratory Data Analysis (EDA)**: This involves visualizing the distribution of features, checking for correlations, and understanding the balance of the target variable (`Potability`).
3.  **Missing Value Imputation**: Missing values in `ph`, `Sulfate`, and `Trihalomethanes` columns are handled by imputing them with the mean of their respective columns.
4.  **Outlier Detection and Handling**: Outliers are identified using the Interquartile Range (IQR) method. While identified, the notebook does not explicitly remove or transform them, but rather notes their presence.
5.  **Feature Scaling**: Numerical features are scaled using `StandardScaler` to ensure that no single feature dominates the model training process.
6.  **Model Training**: Several classification models are trained and evaluated:
    -   Random Forest Classifier
    -   Logistic Regression
    -   Support Vector Machine (SVM)
    -   K-Nearest Neighbors (KNN)
    -   Gaussian Naive Bayes
    -   Decision Tree Classifier
    -   XGBoost Classifier
    -   LightGBM Classifier
7.  **Model Evaluation**: Models are evaluated using `classification_report` and `confusion_matrix` to assess their performance in terms of precision, recall, F1-score, and accuracy.

## Technologies Used
-   Python 3.x
-   pandas
-   numpy
-   matplotlib
-   seaborn
-   scikit-learn
-   termcolor

## How to Run
1.  **Clone the repository**:
    ```bash
    git clone <repository_url>
    cd water-potability-prediction
    ```
2.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```
3.  **Place the dataset**: Ensure `water_potability.csv` is in the `data/` directory.
4.  **Run the Jupyter Notebook**:
    ```bash
    jupyter notebook notebooks/Water_Potability.ipynb
    ```
    Follow the steps in the notebook to execute the analysis and model training.

## Results
The notebook provides detailed classification reports and confusion matrices for each trained model, allowing for a comparative analysis of their effectiveness in predicting water potability.

## Contact
For any questions or suggestions, please open an issue in the repository.
