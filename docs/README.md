# LaunchMintAI: Quickstart & Developer Guide 🛠️

> **Production Edition**: 2.0.0 (Applied Data Science & Machine Learning Architecture)  
> **Backend**: FastAPI + XGBoost + NumPy Vectorized Monte Carlo + ChromaDB  
> **Frontend**: React 19 + TypeScript + Vite 6 + Tailwind CSS  

---

## 📌 Overview

LaunchMintAI provides forensic startup validation by replacing hallucination-prone LLM business advice with an empirical, multi-disciplinary Data Science and Machine Learning architecture:
* **Predictive ML**: V3 Day-0 leak-free XGBoost survival classifier trained on **84,644** verified startups (`0.8099` Holdout ROC-AUC, `0.4351` PR-AUC, `6.19:1` imbalance) with live SHAP TreeExplainer attributions.
* **Quantitative Simulation**: 10,000-run vectorized NumPy Monte Carlo engine computing runway ruin probability $P(\text{ruin})$ and 95% VaR in `<32ms`.
* **Aspect NLP**: VADER Aspect-Based Sentiment Analysis scoring competitor customer friction and Competitor Vulnerability Index (CVI).
* **Grounded Retrieval**: 3-tier Tavily domain waterfall search paired with deterministic Python CAGR/TAM math fallbacks and an adversarial VC Skeptic prompt.

---

## 💻 Prerequisites

* **Python**: 3.10 or higher
* **Node.js**: 18.0 or higher (npm 9+)
* **Git**: Installed and configured

---

## 🚀 Step-by-Step Installation

### 1. Clone the Repository
```bash
git clone https://github.com/Jatin23K/LaunchMintAI.git
cd LaunchMintAI
```

### 2. Backend Setup (FastAPI & ML Pipeline)
```bash
cd backend

# Create and activate virtual environment
python -m venv venv
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# Linux / macOS:
source venv/bin/activate

# Install all dependencies (FastAPI, XGBoost, SHAP, NumPy, ChromaDB, etc.)
pip install -r requirements.txt
```

#### Environment Variables (`backend/.env`)
Create a `.env` file in the `backend/` directory:
```env
# Required for agentic synthesis & grounded research:
GEMINI_API_KEY=your_gemini_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here

# Optional: Key rotation for high-concurrency evaluation
GEMINI_API_KEY_2=your_second_gemini_key
GEMINI_API_KEY_3=your_third_gemini_key
```

#### Verify the Pre-Trained Model
Ensure the trained V3 Day-0 model bundle exists at:
`backend/app/models/artifacts/xgboost_survival_model.joblib`

*(To re-run ingestion and training from scratch across the 84,644 verified Crunchbase startups, run `python backend/scripts/data/process_crunchbase_data.py` followed by `python backend/scripts/models/train_xgboost_survival.py`.)*

#### Start Backend Server
```bash
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```
The API documentation will be available at `http://127.0.0.1:8000/docs`.

---

### 3. Frontend Setup (React 19 / Vite)
Open a new terminal:
```bash
cd frontend

# Install Node dependencies
npm install

# Start development server
npm run dev
```
The application will launch at `http://localhost:5173`.

---

## 🧪 Verification & Benchmark Suite

Run the automated verification scripts to confirm model inference and system integrity:

```bash
# From the repository root (with backend venv activated):

# 1. Re-run Day-0 Crunchbase Ingestion & V3 XGBoost Training + SHAP
python backend/scripts/data/process_crunchbase_data.py
python backend/scripts/models/train_xgboost_survival.py

# 2. Test 10,000-Iteration Vectorized Monte Carlo Simulation (<32ms)
python backend/scripts/models/test_monte_carlo.py
```

Key generated artifacts:
* `backend/app/models/artifacts/xgboost_survival_model.joblib`
* `backend/data/eda_plots/05_shap_feature_importance.png`
* Live holdout metrics via `GET /eval_metrics`

---

## 📖 Deep-Dive Documentation

For full architectural specifications, target leakage audits, and statistical defenses, refer to:
* [`LAUNCHMINT_DOCUMENTATION.md`](../LAUNCHMINT_DOCUMENTATION.md): Applied Data Science case study, 3-stage target leakage post-mortem, and interview defense guide.
* [`ARCHITECTURE_SPEC.md`](ARCHITECTURE_SPEC.md): Complete 5-layer engineering specification.
