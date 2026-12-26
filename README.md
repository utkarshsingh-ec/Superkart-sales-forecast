# SuperKart Sales Forecasting — MLOps Pipeline

Automated pipeline (GitHub Actions) that registers the SuperKart dataset, prepares train/test
splits, tunes XGBoost & Random Forest with MLflow tracking, commits the best model to `main`,
and serves it through a Streamlit app on Streamlit Community Cloud.

| Path | Purpose |
|---|---|
| `data/SuperKart.csv` | Raw dataset |
| `src/data_register.py` | Schema validation + dataset registry |
| `src/data_prep.py` | Cleaning, column removal, train/test split |
| `src/train.py` | GridSearchCV tuning, MLflow tracking, evaluation, model save |
| `model/` | Best model, metrics and input schema (committed by CI) |
| `app/app.py` | Streamlit frontend · `app/requirements.txt` deployment deps |
| `.github/workflows/pipeline.yml` | CI/CD workflow |

Run locally: `pip install -r requirements.txt && python src/data_register.py && python src/data_prep.py && python src/train.py && streamlit run app/app.py`
