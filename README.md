# 🏡 California Housing ML Pipeline

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Numpy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![MIT License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](https://choosealicense.com/licenses/mit/)

An end-to-end Machine Learning pipeline designed to predict California housing prices using Linear Regression. This project focuses on industry-standard data preprocessing, pipeline serialization, and modular code architecture.

---

## 📌 Project Overview

Instead of just training a raw model, this repository implements a structured, production-ready machine learning pipeline. It handles everything from raw data ingestion, advanced cleaning, and engineering to saving the exact transformer states to prevent data leakage during real-time inference.

### ⚡ Key Features:
- **Modular Code Architecture:** Entire pipeline wrapped inside a clean `main()` execution block.
- **Smart Data Cleaning:** Handled missing values using median imputation for robust consistency.
- **Advanced Preprocessing:** Integrated a unified `ColumnTransformer` executing `StandardScaler` for numerical data and `OneHotEncoder` for categorical location features (`ocean_proximity`).
- **Pipeline Serialization:** Dual serialization saving both the trained `LinearRegression` model and the exact `ColumnTransformer` preprocessor into `.pkl` files.

---

## 🛠️ Tech Stack & Dependencies

- **Language:** Python
- **Data Libraries:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn
- **Model Storage:** Pickle

---

## 🚀 Pipeline Architecture & Workflow

1. **Data Ingestion:** Loads the California housing dataset.
2. **Exploratory Data Analysis (EDA):** Generates spatial scatter plots, value distribution histograms, and categorical proximity heatmaps.
3. **Data Imputation:** Dynamically fills missing values in `total_bedrooms` using training-set medians.
4. **Feature Transformation:** Applies scaling and one-hot encoding simultaneously via `ColumnTransformer`.
5. **Model Training:** Trains a `LinearRegression` model on an 80/20 train-test split.
6. **Evaluation:** Outputs $R^2$ Score, MAE, MSE, and RMSE metrics along with error distribution plots.
7. **Export:** Serializes the trained brain (`house_price_model.pkl`) and features brain (`preprocessor.pkl`).

---

## 📊 Evaluation Metrics

The model is evaluated using standard regression benchmarks:
- **$R^2$ Score:** Measures the proportion of variance predictable from the features.
- **Mean Absolute Error (MAE):** Quantifies the average magnitude of errors.
- **Root Mean Squared Error (RMSE):** Highlights large errors or outliers.

---

## 📦 How to Run

1. Clone this repository and navigate to the directory:
   ```bash
   git clone <your-repo-link>
   cd california-housing-ml-pipeline
