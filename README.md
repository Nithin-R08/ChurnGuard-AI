# Customer Churn Prediction System

A production-style churn prediction application built on the Telco Customer Churn dataset. The project includes:

- full EDA and artifact generation
- feature engineering + preprocessing pipeline
- tuned Logistic Regression, Random Forest, and XGBoost models
- saved model bundle for inference
- Flask backend with prediction and analytics APIs
- integrated HTML/Tailwind UI for home, prediction, analytics, and result screens
- SHAP explainability artifacts and local factor explanations on predictions

## Latest local training result

Latest successful local training run: **March 25, 2026**

- Champion model: **XGBoost**
- Accuracy: **74.95%**
- Precision: **51.80%**
- Recall: **80.75%**
- F1 Score: **63.11%**
- ROC-AUC: **84.55%**

Important note: this telecom churn dataset does **not** realistically support an honest 90% to 95% holdout accuracy after proper validation. The current pipeline is tuned for a stronger real-world tradeoff, especially churn recall.

## Project structure

```text
churn_project/
│
├── data/
│   ├── raw/
│   │   └── telco_customer_churn.csv
│   └── reference/
│       └── telecom_data_dictionary.csv
├── models/
│   ├── churn_model.pkl
│   ├── evaluation.json
│   ├── explainability.json
│   ├── feature_importance.csv
│   ├── model_comparison.csv
│   ├── eda_summary.md
│   └── figures/
├── backend/
│   ├── app.py
│   ├── train.py
│   ├── preprocess.py
│   ├── service.py
│   └── config.py
├── frontend/
│   ├── base.html
│   ├── home.html
│   ├── predict.html
│   ├── analytics.html
│   ├── result.html
│   └── static/
│       └── js/
├── app.py
├── requirements.txt
└── README.md
```

## Key capabilities

- `backend/preprocess.py`
  - dataset cleaning
  - feature engineering
  - payload validation
  - sklearn-compatible feature engineering transformer

- `backend/train.py`
  - EDA charts and markdown summary
  - hyperparameter tuning with cross-validation
  - model comparison
  - evaluation metrics + confusion matrix
  - feature importance plot
  - SHAP summary generation

- `backend/app.py`
  - UI routes
  - `POST /predict`
  - `GET /analytics`
  - `GET /health`

- `backend/service.py`
  - prediction service
  - local churn factor derivation
  - analytics payload generation for dashboards

## Run locally

### 1. Install dependencies

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Train the model and generate artifacts

```powershell
python -m backend.train
```

This generates:

- `models/churn_model.pkl`
- `models/evaluation.json`
- `models/model_comparison.csv`
- `models/feature_importance.csv`
- `models/explainability.json`
- charts in `models/figures/`

### 3. Start the Flask app

```powershell
python app.py
```

Open:

- Home: `http://127.0.0.1:5000/`
- Predict form: `http://127.0.0.1:5000/predict-form`
- Analytics dashboard: `http://127.0.0.1:5000/analytics-dashboard`
- Result page: `http://127.0.0.1:5000/result`

## API contract

### `POST /predict`

Accepts a JSON payload with the Telco churn model fields:

```json
{
  "gender": "Female",
  "SeniorCitizen": 0,
  "Partner": "No",
  "Dependents": "No",
  "tenure": 6,
  "PhoneService": "Yes",
  "MultipleLines": "No",
  "InternetService": "Fiber optic",
  "OnlineSecurity": "No",
  "OnlineBackup": "No",
  "DeviceProtection": "No",
  "TechSupport": "No",
  "StreamingTV": "Yes",
  "StreamingMovies": "Yes",
  "Contract": "Month-to-month",
  "PaperlessBilling": "Yes",
  "PaymentMethod": "Electronic check",
  "MonthlyCharges": 89.5,
  "TotalCharges": 537.0
}
```

Returns:

- churn probability
- predicted label
- risk band
- top local factors
- recommendation

### `GET /analytics`

Returns:

- overview metrics
- evaluation metrics
- risk mix
- tenure-risk trend
- contract and payment hotspots
- feature importance
- segment snapshots
- top-risk customers
- SHAP availability summary

## Explainability

The project now generates:

- global feature importance: `models/feature_importance.csv`
- SHAP metadata: `models/explainability.json`
- SHAP summary figure: `models/figures/shap_summary.png`
- local per-customer factor explanations on the result page

## Verification completed

Local verification performed in this workspace:

- `python -m backend.train`
- prediction service smoke test
- analytics payload smoke test
- Flask route checks for `/`, `/predict-form`, `/analytics`
- end-to-end POST to `/predict` followed by `/result`
