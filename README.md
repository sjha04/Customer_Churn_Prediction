# Telecom Customer Churn Prediction

## Project Overview
This project delivers an end-to-end machine learning solution to predict customer churn in the telecommunications sector. It analyzes customer demographics, service usage, and account details to identify at-risk customers. The solution features comprehensive Exploratory Data Analysis (EDA), robust data preprocessing, and predictive modeling using advanced classification algorithms to derive actionable business insights.

## Key Features & Metrics
The project offers a multi-faceted analysis of customer behavior through statistical modeling and visualization:

* Performance Metrics: Evaluates models using business-critical metrics:
    * Accuracy: ~80% overall prediction correctness.
    * ROC-AUC: 0.84, indicating strong separability between churners and non-churners.
    * Recall: Optimized to minimize false negatives (missed churners).
* Exploratory Analysis: Deep dive into churn distribution by:
    * Demographics (Senior Citizens, Partners, Dependents).
    * Services (Phone, Internet, Tech Support).
    * Account Details (Contract Type, Payment Method).
* Predictive Modeling: Implementation and comparison of three distinct classifiers:
    * Logistic Regression: For baseline performance and interpretability.
    * Random Forest: To capture non-linear relationships.
    * XGBoost: For high-performance gradient boosting.
* Feature Importance: Visual ranking of the top factors driving customer churn.

## Technical Stack
* Programming Language: Python 3.8+
* Data Manipulation: Pandas, NumPy
* Visualization: Matplotlib, Seaborn
* Machine Learning: Scikit-Learn, XGBoost
* Environment: Jupyter Notebook / Command Line Interface

## Project Workflow
1.  Requirement Gathering: Defined the business goal of reducing revenue loss by identifying potential churners.
2.  Data Cleaning & Preprocessing:
    * Handled missing values in TotalCharges.
    * Performed target encoding for the Churn variable.
    * Applied One-Hot Encoding for categorical features to prepare data for modeling.
3.  Exploratory Data Analysis (EDA): Conducted univariate and bivariate analysis to uncover patterns and correlations in the data.
4.  Model Development: Trained Logistic Regression, Random Forest, and XGBoost models. Applied feature scaling for distance-based algorithms.
5.  Evaluation & Insight: Compared models using ROC Curves and Confusion Matrices. Extracted feature importance to understand the "why" behind the predictions.

## Key Insights from the Analysis
* Contract Sensitivity: Month-to-month contracts are the single strongest predictor of churn, indicating a need for long-term incentive programs.
* Financial Impact: Higher Monthly Charges correlate strongly with churn rates.
* Service Gaps: Customers who do not subscribe to Tech Support or Online Security services are significantly more likely to leave.
* Tenure Factor: New customers (low tenure) are at the highest risk, suggesting the need for better onboarding experiences.

## How to Use
1.  Clone the Repository:
    ```bash
    git clone [https://github.com/YOUR_USERNAME/Customer-Churn-Prediction.git](https://github.com/YOUR_USERNAME/Customer-Churn-Prediction.git)
    cd Customer-Churn-Prediction
    ```
2.  Install Dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Run the Analysis:
    To execute the training pipeline and see the results in your console:
    ```bash
    python src/churn_model.py
    ```
    Alternatively, explore the notebooks/Churn_Analysis.ipynb for a step-by-step walkthrough.

## File Structure
* src/churn_model.py: Main script for training and evaluating models.
* notebooks/: Jupyter notebooks containing detailed EDA.
* data/: Contains the telecom dataset.
* images/: Generated plots (ROC Curves, Feature Importance).
