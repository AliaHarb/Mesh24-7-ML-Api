# Mesh24/7-ML-Api

FastAPI service for predicting employee **Burn Rate** (`0.0` to `1.0`) using an `ExtraTreesRegressor` scikit-learn pipeline along with local **SHAP** feature explanations for the **Mesh 24/7** platform.

## Project Files
- `main.py` — FastAPI application (`/health` and `/predict` endpoints)
- `burn_rate_model.joblib` — Trained preprocessing pipeline + `ExtraTreesRegressor` model (`v1.0`)
- `requirements.txt` — Python dependencies

## Run Locally
```bash
set API_KEY=your-secret-key
uvicorn main:app --host 0.0.0.0 --port 8000
```
*(On Linux/macOS use `export API_KEY=your-secret-key`)*

## Deploy on Render (Web Service)
- **Root Directory:** `ml_api` *(or leave empty if these files are at the repo root)*
- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`
- **Health Check Path:** `/health`
- **Environment Variables:**
  - `API_KEY` — Secret key required in the `X-API-Key` header for `/predict`
  - `PYTHON_VERSION` — `3.13.5`

## Endpoints
- `GET /health` — Health check (no API key required)
- `POST /predict` — Returns predicted `burn_rate` and local SHAP explanations (requires `X-API-Key` header)
