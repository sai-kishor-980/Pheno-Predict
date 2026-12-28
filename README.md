# PHENOPREDICT

**PHENOPREDICT** is a full-stack agricultural genomics and plant pathology platform for **crop trait prediction** from SNP genotype data and **rice leaf disease diagnosis** with AI-generated management recommendations in **English**, **Telugu**, and **Hindi**.

---

## Key Features

- **Multi-Trait Genotype-to-Phenotype Prediction:** Upload SNP genotype CSV files to run 12 trained XGBoost regression models (`CUDI_REPRO`, `CULT_REPRO`, `CUNO_REPRO`, `GRLT`, `GRWD`, `GRWT100`, `HDG_80HEAD`, `LIGLT`, `LLT`, `LWD`, `PLT_POST`, `SDHT`) and view statistical summaries and prediction history.
- **Rice Leaf Disease Detection & Advisory:** Upload leaf images (`.jpg`, `.jpeg`, `.png`) to classify diseases (`Bacterialblight`, `Blast`, `Brownspot`, `Tungro`) using a TensorFlow/Keras CNN (`best_phase1.keras`), generate image captions and actionable management suggestions via Hugging Face Inference API, and translate suggestions into Telugu (`te`) and Hindi (`hi`).
- **Asynchronous Task Queue Architecture:** Uses a FastAPI gateway (`:9000`), Redis (`:6379`), and dedicated Celery workers (`auth_queue`, `trait_queue`) to decouple client requests from ML inference and backend persistence.
- **Authentication & OTP Verification:** Email/password registration and login with bcrypt password hashing, 6-digit OTP email verification via Nodemailer (cached in Redis with a 10-minute TTL), and JWT session tokens.
- **Multilingual UI:** Supports English, Telugu, and Hindi across trait names and UI copy.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend (`client/`)** | React 19, Vite 7, React Router 7, Tailwind CSS 3, Material UI, Chart.js (`react-chartjs-2`), Recharts, Framer Motion, Axios, React Toastify |
| **Gateway & Workers (`middleware/`, `celery_workers/`, `redis_cache/`)** | Python, FastAPI, Uvicorn, Celery, Redis (`redis-py`), `requests` |
| **Core Backend (`server/`)** | Node.js, Express 4, Mongoose 9 (MongoDB), `bcryptjs`, `jsonwebtoken`, `nodemailer`, `cors`, `dotenv` |
| **ML & AI Services (`server/ml_service/`)** | FastAPI, Uvicorn, XGBoost, `scikit-learn`, `joblib`, `pandas`, `numpy`, TensorFlow/Keras, Pillow, Hugging Face Inference API (`nlpconnect/vit-gpt2-image-captioning`, `google/flan-t5-small`), `pymongo` |

---

## System Architecture

```text
React Frontend (Vite :5173)
   │
   ├──► FastAPI Gateway (:9000) ──► Redis (OTP cache & Celery Broker/Backend :6379)
   │                                    │
   │                    ┌───────────────┴───────────────┐
   │                    ▼                               ▼
   │          Celery Auth Worker             Celery Trait Worker
   │            (queue: auth_queue)            (queue: trait_queue)
   │                    │                               │
   │                    ▼                               ├──► ML Trait Service (:8000, XGBoost)
   │          Node.js / Express (:5000) ◄───────────────┘
   │                    │
   │                    ▼
   │                 MongoDB
   │
   └──► Disease ML Services (:8001 Keras CNN, :8002 HF Caption/Flan-T5) & Express /api/disease
```

### Service Ports

| Service | Port | Entrypoint |
| :--- | :--- | :--- |
| React Frontend (Vite) | `5173` | `client/` |
| Node.js / Express API | `5000` | `server/server.js` |
| Redis Broker & Cache | `6379` | Redis Server |
| ML Trait Service (XGBoost) | `8000` | `server/ml_service/ml_service.py` |
| ML Disease Service (Keras) | `8001` | `server/ml_service/disease_api.py` |
| HF Disease Enrichment API | `8002` | `server/ml_service/predict_with_hf.py` |
| FastAPI Gateway | `9000` | `middleware/gateway.py` |

---

## Project Structure

```text
├── client/                     # React + Vite frontend
│   └── src/
│       ├── api.js              # Gateway API & task polling client
│       ├── App.jsx             # App routes & LanguageProvider wrapper
│       └── LanguageContext.jsx # en/te/hi translations
├── middleware/                 # FastAPI gateway & Celery configuration
│   ├── gateway.py              # /signup, /verify, /login, /trait-predict, /task/{id}
│   ├── celery_app.py           # Celery app & queue routing
│   └── tasks/
│       ├── auth_tasks.py       # Auth tasks proxying to Express
│       └── trait_tasks.py      # Trait prediction & persistence tasks
├── celery_workers/             # Standalone Celery worker entrypoints
│   ├── worker_auth.py
│   └── worker_trait.py
├── redis_cache/                # Redis helpers
│   ├── otp_cache.py            # OTP storage/retrieval/deletion
│   └── rate_limit.py           # Fixed-window rate limiter utility
└── server/                     # Express backend & Python ML services
    ├── server.js               # Express app entrypoint
    ├── models/                 # Mongoose schemas (User, PredictionHistory, DiseaseHistory)
    ├── routes/                 # /api/auth, /api/predictions, /api/disease
    └── ml_service/             # XGBoost & Keras/HF inference services
        ├── train.py            # XGBoost multi-trait training script
        ├── ml_service.py       # Trait prediction API (:8000)
        ├── disease_api.py      # Leaf disease classification API (:8001)
        ├── predict_with_hf.py  # Disease + HF caption/suggestions API (:8002)
        ├── start_servers.bat   # Windows launcher for ML services
        └── multi_trait_models/ # Trained XGBoost JSON models & SNP column lists
```

---

## Prerequisites

- **Node.js** (v18+ recommended, for global `fetch` and Express)
- **Python** (3.10+ recommended)
- **MongoDB** (local or MongoDB Atlas)
- **Redis** (running on `localhost:6379` or configured via `REDIS_URL`)

---

## Environment Variables

Create `.env` files in the respective directories (never commit `.env` files):

### `server/.env`
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
SECRET_KEY=your_jwt_secret
EMAIL_USER=your_gmail_address
EMAIL_PASS=your_gmail_app_password
```

### `middleware/.env`
```env
REDIS_URL=redis://localhost:6379/0
NODE_BASE=http://localhost:5000/api
ML_TRAIT=http://localhost:8000/predict_all
GATEWAY_HOST=0.0.0.0
GATEWAY_PORT=9000
```

### `server/ml_service/.env`
```env
HUGGINGFACE_API_TOKEN=your_huggingface_token
MONGO_URI=your_mongodb_connection_string
DB_NAME=phenopredict
DISEASE_COLLECTION=disease_results
LOCAL_DISEASE_URL=http://127.0.0.1:8001/predict_disease
```

---

## Running the Project

1. **Start Redis** on port `6379`.

2. **Start the Express Backend (`:5000`):**
   ```bash
   cd server
   npm install
   npm run dev
   ```

3. **Start the ML Services (`:8000`, `:8001`, `:8002`):**
   ```bash
   cd server/ml_service
   # Windows:
   start_servers.bat
   ```
   Or start each service individually with `uvicorn`:
   ```bash
   python -m uvicorn ml_service:app --reload --port 8000
   python -m uvicorn disease_api:app --reload --port 8001
   python -m uvicorn predict_with_hf:app --reload --port 8002
   ```

4. **Start the Celery Workers** (from the project root):
   ```bash
   python -m celery -A middleware.celery_app worker --loglevel=info -Q auth_queue -P solo
   python -m celery -A middleware.celery_app worker --loglevel=info -Q trait_queue -P solo
   ```

5. **Start the FastAPI Gateway (`:9000`):**
   ```bash
   python -m uvicorn middleware.gateway:app --host 0.0.0.0 --port 9000 --reload
   ```

6. **Start the React Frontend (`:5173`):**
   ```bash
   cd client
   npm install
   npm run dev
   ```

---

## API Endpoints Summary

- **Gateway (`:9000`):**
  - `POST /signup` — Queue registration & store OTP in Redis
  - `POST /verify` — Validate OTP in Redis & verify user
  - `POST /login` — Queue login & return JWT
  - `POST /trait-predict` — Queue SNP CSV prediction & save history
  - `GET /task/{task_id}` — Poll Celery task status/result
- **Express (`:5000`):**
  - `POST /api/auth/register`, `POST /api/auth/verify`, `POST /api/auth/login`
  - `POST /api/predictions`, `GET /api/predictions/:username`
  - `POST /api/disease`, `GET /api/disease/:username`, `PATCH /api/disease/:username/:index`
- **ML Services:**
  - `POST :8000/predict` & `POST :8000/predict_all` (XGBoost trait prediction)
  - `POST :8001/predict_disease` (Keras leaf disease classification)
  - `POST :8002/predict_with_hf` (Disease classification + HF captioning & suggestions)
