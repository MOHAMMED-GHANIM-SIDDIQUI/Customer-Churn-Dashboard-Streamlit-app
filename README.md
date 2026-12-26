<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/churndash-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/churndash-light.svg" width="100%" alt="Churn Dashboard. Customer churn analysis with Python and Streamlit."></picture>

# Customer Churn Dashboard

A Streamlit app for analysing customer churn. It takes a CSV of customer records and shows the main metrics, risk groups and the factors related to churn.

## Pages

| Page | Contents |
| --- | --- |
| Home | Introduction and instructions |
| Dashboard | Main metrics, churn rate and distribution of risk |
| Analytics | Statistics, customer segments, insights and export |
| Settings | CSV upload and data checks |

## Data format

The CSV should contain the columns below. The names can be changed in [`src/config.py`](src/config.py).

```text
Customer ID, Age, Gender, Tenure, Support Calls, Payment Delay,
Subscription Type, Contract Length, Total Spend, Churn
```

## Setup

```bash
pip install -r requirements.txt
streamlit run app_premium_saas.py
```

With Docker:

```bash
docker compose up --build     # then open http://localhost:8501
```

## Models

[`ml/models_pipeline.py`](ml/models_pipeline.py) trains and compares five models: logistic regression, random forest, gradient boosting, histogram gradient boosting and AdaBoost. The features are created in [`ml/feature_engineering.py`](ml/feature_engineering.py). To train on your own data, use [`scripts/train_churn_model.py`](scripts/train_churn_model.py). A predictions page that lists the ten customers most at risk is available in [`pages/predictions.py`](pages/predictions.py).

## Project structure

```text
app_premium_saas.py   the app
pages/                one file for each page
src/                  settings, loading, analytics and charts
ml/                   features and models
tests/                16 tests for the analytics
docs/                 longer notes
```

## Limitations

- No customer data is included in the repository.
- The 12-month projection uses fixed growth rates from the settings. It is a simple scenario and not a forecast.
