Seoul Bike Rental Demand Prediction Using Machine Learning

Project Overview

This project presents a conceptual supervised machine learning solution for predicting hourly bicycle rental demand in Seoul, South Korea. The target variable is **Rented Bike Count per hour**, predicted from weather, time, seasonal and holiday information.

The report is a **conceptual design**: it explains the problem domain, reviews existing research, describes five regression algorithms, defines an evaluation plan, and provides pseudocode plus flowchart and state-transition diagrams. It does not claim experimental model results.

Dataset

- **Name:** Seoul Bike Sharing Demand
- **Source:** UCI Machine Learning Repository
- **Link:** https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand
- **DOI:** https://doi.org/10.24432/C5F62R
- **Size:** 8,760 hourly records (1 December 2017 – 30 November 2018), 14 columns
- **Target:** `Rented Bike Count`
- **Task:** Supervised regression



Algorithms Compared

1. Linear Regression
2. Ridge Regression
3. Decision Tree
4. Random Forest
5. K-Nearest Neighbors (KNN)

---

## Evaluation Metrics

- **MAE** – Mean Absolute Error (typical error in bicycles)
- **RMSE** – Root Mean Squared Error (penalises large errors; used for model selection)
- **R²** – Coefficient of Determination (share of variation explained)

---

## Proposed Pipeline

1. Load dataset and check for missing/duplicate records.
2. Remove 295 non-functioning hours (`Functioning Day = No`), leaving 8,465 records.
3. Derive `month` and `day of week` from `Date`.
4. Encode categorical variables and scale numerical features using training data only.
5. Split chronologically: first 80% training (6,772 records), final 20% testing (1,693 records).
6. Tune hyperparameters using time-series validation.
7. Select model using validation RMSE.
8. Evaluate all five models on the test set using MAE, RMSE and R².

