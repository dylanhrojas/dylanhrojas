# 🏗️ My Projects

Welcome to my project portfolio! Here you'll find some of the projects I've worked on, showcasing my skills in programming, data analysis, and software development.

---

## 1. **NYC Taxi Demand Forecasting on AWS** (In progress)
**Description:** Hourly taxi demand forecasting for NYC's 20 busiest pickup zones, using 2025 yellow-taxi trips (~48.7M rows). The data pipeline loads raw data into S3, cleans and aggregates it by hour with Athena, and stores the result as Parquet, with infrastructure managed in Terraform. A LightGBM model forecasts the next 24 hours, validated with a rolling-origin backtest (never a random split), and a FastAPI endpoint serves the forecast locally. The dashboard is pending.

**Technologies:** AWS S3, Amazon Athena, Terraform, SQL, Parquet, Python, LightGBM, FastAPI, Pydantic, pytest

**Repository:** [GitHub Link](https://github.com/dylanhrojas/nyc-taxi-demand)

**Key Results:** Hourly dataset of 175,200 rows (20 zones × 8,760 hours) | Month-partitioned Parquet cut data scanned in a benchmark query from 5.21 GB (CSV) to 11 MB, and median runtime from 1.71 s to 0.78 s | 18:00 is the most common peak hour (10 of 20 zones) | Rolling-origin backtest (Sep–Dec 2025): MAE 25.9 vs. 36.8 for a seasonal-naive baseline (29.7% lower), WAPE 15.4%

## 2. **Employee Attrition Predictor**
**Description:** End-to-end binary classifier that estimates the probability that an employee leaves a company, using the IBM HR Analytics dataset (synthetic, 1,470 employees). Includes model comparison with cross-validation and hyperparameter tuning, a reusable preprocessing pipeline, and deployment through a FastAPI endpoint and a Streamlit form, containerized with Docker Compose. Covered with pytest tests and a GitHub Actions CI that trains the model and builds the Docker images.

**Technologies:** Python, Pandas, Scikit-learn, XGBoost, Statsmodels, FastAPI, Streamlit, Pydantic, Docker, pytest, GitHub Actions, Jupyter Notebooks

**Repository:** [GitHub Link](https://github.com/dylanhrojas/employee-attrition-predictor)

**Key Results:** Logistic Regression selected over XGBoost and Random Forest (which overfit heavily) | Test set: recall 0.66, F2 0.57, ROC AUC 0.81 | Interpretable coefficients (overtime, business travel and time since last promotion increase risk)

## 3. **Discriminant Feature Analysis in Lipids: Mouse vs NMR** (Private)
**Description:** Comprehensive analysis of molecular lipid data with supervised classification. Includes data exploration, feature engineering, machine learning model training, and embedding generation for pattern visualization in lipid membranes.

**Technologies:** Python, NumPy, Pandas, Scikit-learn, XGBoost, t-SNE, UMAP, Jupyter Notebooks

**Repository:** Private

**Key Results:** Classification models with F1-score ≈ 1.0, also with scale-invariant features only | Embeddings (UMAP) with Silhouette scores of 0.751 (CHOL) and 0.810 (DPSM) | NMR cholesterol subpopulations identified (k=3, Adjusted Rand Index 0.93) | Identification of key discriminant features using XGBoost

## 4. **E-Commerce EDA**
**Description:** Exploratory Data Analysis (EDA) of 541,909 online retail transactions, including data cleaning, RFM customer segmentation, visualization and reporting of insights.

**Technologies:** Python, Pandas, Matplotlib, Seaborn

**Repository:** [GitHub Link](https://github.com/dylanhrojas/ecommerce-eda)

---

> ⚡ Note: This list is regularly updated as I work on new projects. Feel free to explore the repositories to see the code and demos!
