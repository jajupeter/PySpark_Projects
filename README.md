
# 🚀 PySpark Projects Portfolio

This repository showcases a curated collection of end-to-end **PySpark projects**, ranging from foundational DataFrame operations to full-scale machine learning pipelines. These projects highlight hands-on experience with **distributed data processing**, **exploratory analysis**, and **ML model development** using Apache Spark.

---

## 📂 Project Categories

### 🔹 1. Basic Introduction

#### 📘 [`Basic_introduction.ipynb`](./Basic_introduction.ipynb)  
A beginner-friendly walkthrough of essential PySpark DataFrame operations, including:
- Creating and reading DataFrames
- Data schema inspection
- Basic transformations (`select`, `filter`, `groupBy`)
- A brief comparison between DataFrames and RDDs

---

### 📊 2. Exploratory Data Analysis (EDA)

#### 📘 [`Filtering_sorting_Data.ipynb`](./Filtering_sorting_Data.ipynb)  
Focused on building intuition with real-world tabular data:
- Filtering rows based on conditions
- Sorting by multiple columns
- Summarizing statistics
- Spark SQL for interactive querying

#### 📘 [`Stock_market EDA.ipynb`](./Stock_market%20EDA.ipynb)  
Time-series EDA using stock market data:
- Handling nulls and missing values
- Calculating rolling averages and volatility
- Exporting for visualization
- Use of PySpark for time-based aggregations

---

### 🤖 3. Machine Learning Projects

#### 🎯 [`Linear_regression_Pyspark.ipynb`](./Linear_regression_Pyspark.ipynb)  
Regression modeling using PySpark MLlib:
- Feature engineering with `VectorAssembler`
- Train/test split
- Performance metrics (RMSE, R²)
- Example: predicting continuous outcomes such as price or salary

#### 🌲 [`Random_Forest_classification.ipynb`](./Random_Forest_classification.ipynb)  
Robust classification using Random Forest:
- Categorical encoding with `StringIndexer`
- Model training and predictions
- Evaluation with confusion matrix & accuracy
- Suitable for binary/multi-class problems

#### 📉 [`customer_churn_classification_Pyspark.ipynb`](./customer_churn_classification_Pyspark.ipynb)  
Churn prediction for customer retention analysis:
- Decision Tree-based classification
- Handling imbalanced datasets
- Feature transformation
- Evaluation with precision/recall

#### 🎬 [`Recommendation_System_ML.ipynb`](./Recommendation_System_ML.ipynb)  
Collaborative filtering using the ALS algorithm:
- Matrix factorization for personalized suggestions
- MovieLens-style dataset (userId, movieId, rating)
- Top-N recommendations per user
- Use case: building a scalable recommendation engine

---

## 🛠️ Technologies Used

| Technology              | Description                                      |
|-------------------------|--------------------------------------------------|
| ⚡ **Apache Spark (PySpark)**  | Distributed data processing engine for big data |
| 📈 **Spark MLlib**             | Machine learning library built into Spark        |
| 📒 **Jupyter Notebooks**       | Interactive development and analysis environment |
| 🐼 **Pandas**                  | Python library for tabular data (comparison use) |
| 📊 **Matplotlib / Seaborn**   | Visualization libraries for data exploration     |
| 🧠 **Datasets**                | MovieLens, stock market, customer churn datasets |




