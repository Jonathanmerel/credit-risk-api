# Credit Risk API 

> API REST de predicción de riesgo crediticio usando Machine Learning, construida con FastAPI + PostgreSQL + Scikit-learn.

[![CI/CD](https://github.com/Jonathanmerel/credit-risk-api/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/Jonathanmerel/credit-risk-api/actions)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?logo=fastapi)](https://fastapi.tiangolo.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## ¿Qué hace?

Dada la información financiera y demográfica de un solicitante de crédito, el modelo predice su nivel de riesgo:

| Label      | Descripción                                              | Acción recomendada          |
|------------|----------------------------------------------------------|-----------------------------|
|  **LOW**  | Perfil crediticio sólido                                 | Aprobar con condiciones estándar |
|  **MEDIUM**| Historial mixto o indicadores moderados                | Revisar manualmente          |
|  **HIGH** | Múltiples indicadores de riesgo elevado                 | No aprobar sin colateral     |

---

## Stack técnico

```
FastAPI 0.111        → Framework REST asíncrono
PostgreSQL 16        → Persistencia de logs de predicción
SQLAlchemy 2.0       → ORM asíncrono
Scikit-learn 1.4     → Gradient Boosting Classifier
imbalanced-learn     → SMOTE para balance de clases
Pydantic v2          → Validación de schemas
Docker + Compose     → Containerización
GitHub Actions       → CI/CD automático
```

---

## Inicio rápido

### 1. Clonar y configurar entorno

```bash
git clone https://github.com/Jonathanmerel/credit-risk-api.git
cd credit-risk-api

cp .env.example .env
# Edita .env con tus credenciales
```

### 2. Levantar con Docker Compose

```bash
docker compose up --build
```

La API estará disponible en `http://localhost:8000`

### 3. Sin Docker (desarrollo local)

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Entrenar modelo (genera ml/artifacts/model_v1.pkl)
python -m ml.model

# Levantar API
uvicorn api.main:app --reload --port 8000
```

---

## Uso de la API

### Autenticación

Todas las requests deben incluir el header:
```
X-API-Key: tu-api-key
```

### Predecir riesgo crediticio

```bash
curl -X POST http://localhost:8000/api/v1/predictions/ \
  -H "Content-Type: application/json" \
  -H "X-API-Key: tu-api-key" \
  -d '{
    "annual_income": 45000,
    "total_debt": 12000,
    "credit_score": 680,
    "loan_amount": 15000,
    "loan_term_months": 36,
    "age": 34,
    "employment_status": "employed",
    "years_employed": 5.5,
    "num_credit_lines": 3,
    "missed_payments_12m": 0
  }'
```

**Respuesta:**
```json
{
  "request_id": "a3f2c1d0-...",
  "risk_label": "LOW",
  "risk_score": 0.1234,
  "confidence": 0.8821,
  "model_version": "1.0.0",
  "explanation": {
    "credit_score_normalized": 0.3512,
    "debt_to_income_ratio": 0.2104,
    "missed_payments_12m": 0.1823,
    "high_risk_flags": 0.0945
  }{
  "recommendation": " Riesgo bajo (score: 0.12). Perfil crediticio sólido. Aprobar con condiciones estándar.",
  "response_ms": 18.4
}
```

### Historial de predicciones

```bash
curl http://localhost:8000/api/v1/predictions/history?limit=10 \
  -H "X-API-Key: tu-api-key"
```

### Health check

```bash
curl http://localhost:8000/health
```

---

## Features del modelo

El modelo GBM trabaja con 12 features ingeniadas:

| Feature                  | Descripción                              |
|--------------------------|------------------------------------------|
| `debt_to_income_ratio`   | Deuda total / Ingreso anual              |
| `credit_score_normalized`| Score crediticio normalizado 0-1         |
| `loan_to_income_ratio`   | Monto del préstamo / Ingreso anual       |
| `monthly_payment_estimate`| Estimación del pago mensual             |
| `payment_burden`         | Pago mensual / Ingreso mensual           |
| `employment_encoded`     | Situación laboral codificada             |
| `years_employed`         | Años en el empleo actual                 |
| `missed_payments_12m`    | Pagos omitidos últimos 12 meses          |
| `num_credit_lines`       | Líneas de crédito abiertas               |
| `age_group`              | Grupo etario (4 bandas)                  |
| `credit_score_band`      | Banda de score (poor/fair/good/exc.)     |
| `high_risk_flags`        | Conteo de indicadores de alto riesgo     |

---

## Tests

```bash
# Todos los tests
pytest tests/ -v

# Con reporte de cobertura
pytest tests/ --cov=api --cov=core --cov=ml --cov-report=term-missing

# Solo tests del pipeline ML
pytest tests/test_ml.py -v
```

---

## Estructura del proyecto

```
credit-risk-api/
├── api/
│   ├── main.py              # FastAPI app + middleware + lifespan
│   ├── models.py            # Pydantic schemas (request/response)
│   └── routes/
│       └── predictions.py   # Endpoints POST /predictions/
├── core/
│   ├── config.py            # Settings via variables de entorno
│   ├── database.py          # SQLAlchemy async + modelo ORM
│   └── security.py          # Validación de API Keys
├── ml/
│   ├── pipeline.py          # Feature engineering (12 features)
│   ├── model.py             # Entrenamiento GBM + ModelService singleton
│   └── artifacts/           # modelo_v1.pkl (gitignored)
├── tests/
│   ├── test_api.py          # Tests de integración de endpoints
│   └── test_ml.py           # Tests unitarios del pipeline ML
├── notebooks/
│   └── 01_eda_training.ipynb
├── Dockerfile               # Multi-stage build
├── docker-compose.yml       # API + PostgreSQL + PgAdmin
└── .github/workflows/
    └── ci-cd.yml            # Tests → Build → Deploy
```

---

## Variables de entorno

| Variable            | Descripción                      | Default                |
|---------------------|----------------------------------|------------------------|
| `DATABASE_URL`      | URL de conexión PostgreSQL       | (requerido)            |
| `ALLOWED_API_KEYS`  | CSV de API keys válidas          | (requerido)            |
| `SECRET_KEY`        | Clave secreta de la app          | (requerido en prod)    |
| `MODEL_PATH`        | Ruta del modelo .pkl             | `ml/artifacts/model_v1.pkl` |
| `ENVIRONMENT`       | `development` / `production`     | `production`           |
| `DEBUG`             | Logs SQL y debug info            | `false`                |

---

## Autor

**Jonathan Merel** — AI & Automation Specialist  
 Panamá, PA  
 [jonathanmerel.github.io](https://jonathanmerel.github.io)  
 [LinkedIn](https://www.linkedin.com/in/jonathan-merel-1747b426a/)  
 [GitHub](https://github.com/Jonathanmerel)

---

## Licencia

MIT — Libre para uso, modificación y distribución.
