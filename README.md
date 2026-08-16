# Online Retail Revenue Prediction

## Project Overview

This project analyzes online retail transaction data and uses machine learning to predict future customer-month revenue.

The project demonstrates a complete machine learning workflow including data cleaning, exploratory data analysis, feature engineering, model development, evaluation, hyperparameter tuning, and model saving.

## Dataset

The dataset contains online retail transactions with information such as:

- Invoice number
- Product code
- Product description
- Quantity
- Invoice date
- Unit price
- Customer ID
- Country

The dataset contains more than 500,000 transaction records.

## Objectives

- Analyze customer purchasing behavior
- Identify revenue trends
- Understand high-value customers
- Engineer historical customer behavior features
- Predict future customer-month revenue
- Compare different machine learning models
- Tune the final model

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Joblib

## Machine Learning Models

The following approaches were tested:

1. Linear Regression
2. Improved Linear Regression
3. Log-Transformed Linear Regression
4. Random Forest Regression
5. History-Based Random Forest
6. Tuned Random Forest

## Final Model

The final model is a tuned Random Forest Regressor.

Parameters:

- `n_estimators = 300`
- `max_depth = 10`
- `min_samples_leaf = 2`

### Performance

| Metric | Score |
|---|---:|
| MAE | £478.40 |
| RMSE | £3,431.65 |
| R² | 0.1457 |
| SMAPE | 51.03% |

## Key Findings

- November 2011 had the highest monthly revenue.
- February 2011 had the lowest monthly revenue.
- Historical average customer revenue was the most important predictive feature.
- Historical customer behavior provided better predictive information than only the previous month's activity.
- The model struggled with sudden extreme revenue spikes.

## Limitations

The model cannot reliably predict unexpected high-value purchases when there is insufficient historical information indicating that such a purchase will occur.

Future versions could incorporate:

- Product-level features
- Seasonality
- Promotions
- Customer segmentation
- Recency and frequency features
- More advanced time-series models
- Gradient boosting models

## Project Structure

```text
ML_PROJECT_01_ECOMMERCE/
│
├── data/                       # FOLDER
├── models/                     # FOLDER
│   └── online_retail_random_forest.pkl
├── notebooks/                  # FOLDER
│   └── 01_Online_Retail_Analysis.ipynb
├── src/                        # FOLDER
├── visualizations/             # FOLDER
├── README.md                   # FILE


---

### Important

Don't worry about **deployment** yet.

We first want to make the project clean and understandable.

After this, we'll do something very important for your portfolio:

**GitHub → screenshots/visualizations → requirements.txt → clean project structure → Git commit → GitHub upload.**

And we'll do it step-by-step, with me explicitly saying **FILE** or **FOLDER** every time.