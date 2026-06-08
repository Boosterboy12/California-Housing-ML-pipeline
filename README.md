## 📌 Project Overview
This project delivers a production-ready Machine Learning pipeline designed to predict California housing prices. Instead of just training a raw model, it implements a structured, modular architecture to handle data from raw ingestion to model deployment.

### ⚡ Key Features:
- **Smart Data Cleaning:** Handled missing values using median imputation for robust data consistency.
- **Advanced Preprocessing:** Configured a unified `ColumnTransformer` executing `StandardScaler` for numerical scaling and `OneHotEncoder` for categorical feature transformation.
- **Pipeline Serialization:** Saved both the trained `LinearRegression` model and the exact `ColumnTransformer` preprocessor into `.pkl` files for flawless real-time inference.
