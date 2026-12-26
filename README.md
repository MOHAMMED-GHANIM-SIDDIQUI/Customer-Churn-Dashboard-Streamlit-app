<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/churndash-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/churndash-light.svg" width="100%" alt="Customer churn dashboard"></picture>

# Customer churn dashboard

A Streamlit app that shows which customers are likely to leave. You upload a CSV, and it gives you charts, risk groups and the reasons behind them.

## What is inside

| Page | What you see |
| --- | --- |
| Home | What the app does and how to start |
| Dashboard | Key numbers, how many customers left, and how risk is spread |
| Analytics | Statistics, customer segments, insights and an export |
| Settings | CSV upload and checks on your data |

## Your data

The CSV needs these columns. To use other names, change them in [`src/config.py`](src/config.py).

```text
Customer ID, Age, Gender, Tenure, Support Calls, Payment Delay,
Subscription Type, Contract Length, Total Spend, Churn
```

## Run it

```bash
pip install -r requirements.txt
streamlit run app_premium_saas.py
```

Or with Docker:

```bash
docker compose up --build     # then open http://localhost:8501
```

## The models

[`ml/models_pipeline.py`](ml/models_pipeline.py) trains five models and compares them: logistic regression, random forest, gradient boosting, histogram gradient boosting and AdaBoost. [`ml/feature_engineering.py`](ml/feature_engineering.py) builds the inputs. Train them on your own file with [`scripts/train_churn_model.py`](scripts/train_churn_model.py). The code for a page of predictions, with the ten customers most at risk, is in [`pages/predictions.py`](pages/predictions.py).

## Folders

```text
app_premium_saas.py   the app
pages/                one file for each page
src/                  settings, loading, analytics and charts
ml/                   features and models
tests/                16 tests for the analytics
docs/                 longer notes
```

## Limits

- No customer data is included. Bring your own, or a public churn dataset.
- The 12-month projection uses fixed growth rates from the settings. It is a "what if", not a forecast.
