# LaunchMintAI: Forensic Startup Intelligence & Quantitative Validation Platform 🚀

[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![XGBoost](https://img.shields.io/badge/XGBoost-Day--0_Gated-EB5424?style=for-the-badge)](https://xgboost.readthedocs.io/)
[![NumPy](https://img.shields.io/badge/NumPy-10k_Monte_Carlo-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![React 19](https://img.shields.io/badge/React-19_Tactical_HUD-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Status](https://img.shields.io/badge/Status-Production_Ready-success?style=for-the-badge)]()

> **Applied Data Science & Machine Learning Platform**  
> Validating Day-0 Pre-Seed Venture Concepts across 84,644 Verified Historical Venture Cohorts (1995–2014) with Leak-Free Predictive Modeling, Vectorized Monte Carlo Simulations, and Aspect-Based Competitor Sentiment NLP.

## Executive Problem & Engineering Solution

* **The Problem It Kills:** Venture Runway Blindspots & Target Leakage in Survival Models.
  * **The Reality:** Most early-stage startups fail, yet founders manage cash using static linear Excel burn sheets and rely on sycophantic LLM prompts. Published startup ML models also routinely suffer from severe target leakage (using post-formation funding rounds or lifetime employee counts to "predict" Day-0 survival).
  * **How Naive Engineers Fail:** They train ML models on Crunchbase without strict Day-0 feature gating (creating inflated 0.92+ ROC-AUC models that collapse on real pre-seed founders), or run slow Python loops for Monte Carlo simulations.
  * **The Architectural Solution:** A 3-stage leak-free XGBoost survival model (`scale_pos_weight=6.19`, **0.8099 Holdout ROC-AUC**, **0.4351 PR-AUC** on 84,644 verified startups using true founder counts joined from `relationships.csv`), paired with a vectorized 2D NumPy Monte Carlo engine simulating 10,000 stochastic cash-flow paths in parallel (`< 32ms`) and VADER Aspect-Based Sentiment NLP.
  * **The Impact:** Delivers calibrated Day-0 survival probabilities with live `shap.TreeExplainer` attributions, 10,000-run Probability of Ruin $P(\text{ruin} \le t)$ and 95% VaR in **$< 32\text{ms}$**, and structured competitor pain-point scoring inside a live FastAPI + React HUD.

---

---

## 📌 Executive Summary

Early-stage venture validation is fundamentally broken: over 90% of tech startups fail within 36 months, yet founders and angel investors routinely rely on subjective bias or generic LLM "roasters" that hallucinate market sizes and invent survival numbers.

**LaunchMintAI** replaces ungrounded generative advice with an empirical, multi-disciplinary **Applied Data Science and Quantitative Simulation Architecture**:
1. **Predictive Machine Learning**: Regularized XGBoost survival classifier trained on 84,644 historical Crunchbase startups (verified founding dates 1995–2014) using strictly **Day-0 pre-seed observable features** including true founder counts joined from `relationships.csv` (Holdout ROC-AUC: **0.8099**, PR-AUC: **0.4351**, ~3.1× lift over 13.91% base rate).
2. **Quantitative Financial Modeling**: Vectorized 10,000-iteration NumPy Monte Carlo engine calculating path-dependent cash flow bounds, absorbing bankruptcy barriers, runway ruin probability $P(\text{ruin})$, and 95% Value at Risk (VaR) in **$< 32\text{ms}$**.
3. **Aspect-Based Sentiment NLP**: Tokenized VADER Aspect NLP extracting customer friction vectors (Pricing, Product Reliability, Support Latency) across competitor reviews to compute Competitor Vulnerability Indices (CVI).
4. **Grounded Adversarial Retrieval**: 3-tier domain search waterfall (Tavily) paired with deterministic Python math fallbacks and an adversarial VC Skeptic prompt to suppress founder confirmation bias.
5. **Tactical UI Integration**: React 19 / Vite 6 tactical terminal connected via FastAPI to render real-time calibrated survival percentages and live SHAP TreeExplainer attributions.

---

## 🏛️ 5-Pillar System Architecture

```
                                ┌──────────────────────────────────────────────────────────┐
                                │                 LaunchMintAI DS ENGINE                   │
                                └──────────────────────────────────────────────────────────┘
                                                              │
          ┌──────────────────────────┬────────────────────────┴───────────────────────┬──────────────────────────┐
          ▼                          ▼                                                ▼                          ▼
    [PILLAR 1: ML]        [PILLAR 2: QUANT/STATS]                              [PILLAR 3: NLP]           [PILLAR 4: RETRIEVAL]
   XGBoost Survival          10,000-Run Monte Carlo                               Competitor Pain            3-Tier Grounded
      Classifier               Financial Simulation                              Sentiment Analysis         Waterfall Search
    (Day-0 Gated)                  (Vectorized)                                     (Aspect VADER)           (Tavily + Python)
          │                              │                                                │                          │
Trained on 84,644              Runs 10,000 parallel                             Scrapes competitor reviews  Tier-1 research domains
verified startups.             paths in vectorized NumPy:                       and scores customer pain   (Statista/Gartner) +
Outputs survival prob %        - Bear/Base/Bull cash flows                      density across pricing,    deterministic Python
+ SHAP explainability.         - Runway P(ruin) & 95% VaR                       support, and uptime.       CAGR/TAM math fallbacks.
```

---

## 🔬 Forensic Case Study: 3-Stage Target Leakage Audit (V1 → V2 → V3)

Auditing our Crunchbase pipeline caught **two distinct layers of target leakage** before arriving at a truly leak-free Day-0 model:
* **V1 (Funding-Leaked — `0.9249` ROC-AUC):** Included cumulative `funding_total_usd`, `funding_rounds`, and `milestones`, allowing trees to memorize the target definition (`acquired | ipo | operating with >=$5M or >=3 rounds`).
* **V2 (Relationship-Leaked — `0.8512` ROC-AUC):** Purged funding variables, but mapped `objects.csv`'s `relationships` column (which counts **all lifetime employees, VPs, advisors, and board members**) to `founder_team_size`, and filled missing `founded_at` dates with `2008`—leaking post-formation headcount growth and missingness.
* **V3 (True Day-0 Leak-Free — `0.8099` Holdout ROC-AUC):** Joined `relationships.csv` filtered strictly to `founder` / `co-founder` titles to compute true Day-0 founder counts, and dropped rows with missing `founded_at` dates (`N = 84,644` verified startups, `1995–2014`).

| Metric / Property | V1 (Funding-Leaked) | V2 (Relationship-Leaked) | V3 (True Day-0 Leak-Free) |
| :--- | :---: | :---: | :---: |
| **Feature Space** | Post-outcome funding & milestones | `objects.csv` lifetime `relationships` + `fillna(2008)` | **True Day-0 `founder_team_size` (`relationships.csv`), `is_tier_1_hub`, `competitor_cohort_density`, 12 verticals** |
| **Verified Cohort Size** | 189,970 *(incl. null dates)* | 189,970 *(incl. null dates)* | **84,644** *(verified `founded_at` 1995–2014)* |
| **5-Fold CV ROC-AUC** | 0.9199 ± 0.0012 | 0.8497 ± 0.0017 | **0.8098 ± 0.0031** |
| **Holdout Test ROC-AUC** | 0.9249 *(Leaked)* | 0.8512 *(Leaked proxy)* | **0.8099** *($N=16,929$ holdout)* |
| **Holdout Test PR-AUC** | 0.7630 *(Inflated)* | 0.4789 *(Inflated)* | **0.4351** *(~3.1× lift over 13.91% base rate)* |
| **Optimal F1 Score** | 0.7444 | 0.4286 | **0.4623** *(@ $\tau = 0.668$, P=0.404, R=0.541)* |
| **Brier Calibration Loss** | 0.0872 | 0.1562 | **0.1767** |
| **Frontend/ML Coupling** | Disconnected | Coupled via FastAPI | **Coupled via Live FastAPI + SHAP TreeExplainer** |

---

## 📊 Exploratory Data Analysis & Empirical Evidence

The verified Crunchbase venture cohort (`84,644` startups with non-null founding dates, `1995–2014`) exhibits strong class imbalance and geographic/vertical dispersion:

| Metric | Empirical Value | Applied Data Science Significance |
| :--- | :---: | :--- |
| **Verified Cohort Size** | 84,644 | Strict non-null `founded_at` (1995–2014) for clean vintage density. |
| **Positive Class ($Y=1$)** | 11,773 (13.91%) | Startups achieving acquisition, IPO, or sustained capital velocity. |
| **Negative Class ($Y=0$)** | 72,871 (86.09%) | Startups closed, defunct, or stranded. |
| **Class Imbalance Ratio** | **6.19 : 1** | Optimized via `scale_pos_weight = 6.19` without SMOTE distortion. |
| **Tier-1 Tech Hub Share** | 33.5% | SF, NYC, Boston, London, Tel Aviv, Bangalore, Singapore cohorts. |

Visual artifacts stored in `backend/data/eda_plots/`:
* `01_class_imbalance.png`: Startup survival class distribution.
* `02_survival_by_macro_vertical.png`: Structural survival variances across 12 sectors.
* `03_funding_distribution_kde.png`: Bimodal capital separation.
* `04_correlation_heatmap.png`: Inter-feature covariance matrix.
* `05_shap_feature_importance.png`: Global SHAP TreeExplainer feature attributions (regenerated on V3 leak-free model).

---

## ⚙️ Technical Stack

* **Machine Learning**: `xgboost`, `shap` (TreeExplainer), `scikit-learn`, `joblib`.
* **Quantitative Simulation**: `numpy` (Vectorized SIMD broadcasting, Gaussian stochastic processes).
* **NLP**: `nltk` (VADER Aspect-Based Sentiment Analysis).
* **Backend API**: `fastapi`, `uvicorn`, `pydantic`, `sqlmodel`, `chromadb`, `slowapi`.
* **Frontend Client**: `react` 19, `typescript`, `vite` 6, `tailwindcss`, `lucide-react`.
* **Retrieval & Research**: `tavily-python`, `google-generativeai`.

---

## 🔌 API Reference & Serving Schemas

### 1. Day-0 Survival Prediction & Live SHAP Attribution
```http
POST /predict_survival
Content-Type: application/json

{
  "macro_vertical": "SaaS & Enterprise",
  "founder_team_size": 4,
  "is_tier_1_hub": 1,
  "competitor_cohort_density": 850
}
```
**Response (in $<15\text{ms}$):**
```json
{
  "status": "success",
  "macro_vertical": "SaaS & Enterprise",
  "survival_probability": 0.4682,
  "survival_percentage": "46.8%",
  "risk_tier": "MODERATE_RISK",
  "sector_baseline": "14.7%",
  "delta_vs_baseline": "+32.1%",
  "shap_drivers": {
    "positive_factors": [
      "+18.4% · Core Team & Founder Size",
      "+12.1% · Tier 1 Venture Hub Location"
    ],
    "risk_factors": [
      "-4.2% · Sector Cohort Density"
    ]
  },
  "model_metadata": {
    "algorithm": "XGBoost Classifier + SHAP TreeExplainer (V3 Day-0 Leak-Free)",
    "training_samples": 67715,
    "test_roc_auc": 0.8099,
    "test_pr_auc": 0.4351
  }
}
```

### 2. 10,000-Iteration Vectorized Monte Carlo Simulation
```http
POST /simulate_financials
Content-Type: application/json

{
  "macro_vertical": "SaaS & Enterprise",
  "initial_capital_usd": 2500000.0,
  "monthly_burn_rate_usd": 60000.0,
  "monthly_revenue_baseline_usd": 20000.0,
  "target_horizon_months": 36,
  "num_simulations": 10000
}
```

### 3. Verified V3 Survival Model Evaluation Metrics
```http
GET /eval_metrics
```

---

## 📂 Repository Structure

```text
LaunchMintAI/
├── backend/
│   ├── app/
│   │   ├── main.py                     # FastAPI application gateway & REST endpoints
│   │   ├── services/
│   │   │   ├── survival_engine.py      # Day-0 XGBoost survival classifier & SHAP explainer
│   │   │   ├── monte_carlo_engine.py   # Vectorized 10,000-run NumPy cash simulation (<32ms)
│   │   │   ├── sentiment_nlp_engine.py # VADER Aspect-Based Sentiment Analysis (Pricing/Uptime/Support)
│   │   │   ├── market_search.py        # 3-Tier domain authority waterfall search (Tavily)
│   │   │   └── evidence_model.py       # Deterministic regex fact extraction & credibility scoring
│   │   └── models/artifacts/           # Serialized XGBoost model bundle (.joblib)
│   ├── data/
│   │   ├── eda_plots/                  # 5 empirical figures (class imbalance, vertical survival, correlation, SHAP)
│   │   └── processed/                  # Processed leak-free Crunchbase parquet/csv cohorts
│   └── scripts/
│       ├── data/                       # Crunchbase relational ingestion & founder-only Day-0 feature engineering
│       └── models/                     # Day-0 XGBoost training, 5-fold CV & SHAP validation pipeline
├── frontend/
│   ├── features/                       # Tactical UI modules (VC Roast, War Room, Validator, Pitch Forge)
│   └── services/geminiService.ts       # Frontend API bridge & multi-agent routing
├── docs/
│   ├── ARCHITECTURE_SPEC.md            # Exhaustive 5-layer engineering & mathematical specification
│   └── README.md                       # Developer setup & local execution guide
└── LAUNCHMINT_DOCUMENTATION.md         # Applied DS Case Study, Target Leakage Post-Mortem & Defense Guide
```

---

## 🚀 Quickstart & Local Setup

### 1. Prerequisites
* **Python**: 3.10+
* **Node.js**: 18+ (npm 9+)

### 2. Backend Installation
```bash
cd backend
python -m venv venv
# Windows:
.\venv\Scripts\Activate.ps1
# Linux / macOS:
source venv/bin/activate

pip install -r requirements.txt
```

Create `backend/.env`:
```env
GEMINI_API_KEY=your_gemini_key
TAVILY_API_KEY=your_tavily_key
```

Run FastAPI Server:
```bash
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

### 3. Frontend Installation
```bash
cd frontend
npm install
npm run dev
```
Client runs at `http://localhost:5173`.

### 4. Run Automated Verification Suite
```bash
# Re-run Day-0 Crunchbase Ingestion & XGBoost Training + SHAP
python backend/scripts/data/process_crunchbase_data.py
python backend/scripts/models/train_xgboost_survival.py

# Verify 10,000-Run Vectorized Monte Carlo Engine (<32ms)
python backend/scripts/models/test_monte_carlo.py
```

---

## 📚 Technical Documentation

* [`LAUNCHMINT_DOCUMENTATION.md`](LAUNCHMINT_DOCUMENTATION.md): Applied Data Science forensic post-mortem, target leakage analysis, and technical defense guide for Senior Applied DS interviews.
* [`docs/ARCHITECTURE_SPEC.md`](docs/ARCHITECTURE_SPEC.md): Comprehensive 5-layer system and data science engineering specification.
* [`docs/README.md`](docs/README.md): Quickstart setup and developer environment guide.

---

## 📄 License

MIT License. Engineered for forensic startup validation and data science excellence.
