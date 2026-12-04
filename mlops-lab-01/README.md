# MLOps Lab 01 - Churn API

## Deployment

1. Install dependencies: pip install -r requirements_venv.txt
2. Train and register a model: python src/train.py
3. Start the API: uvicorn src.api:app --reload
4. Health check: http://127.0.0.1:8000/health
