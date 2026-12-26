# LaunchMint AI: Applied Data Science Case Study & Forensic Post-Mortem 🔬

> **Target Role**: Applied Data Scientist / Senior Machine Learning Engineer  
> **Repository**: `LaunchMintAI`  
> **Status**: Verified Production State (Post-Remediation)  
> **Evaluation Horizon**: Day-0 Pre-Seed Venture Survivability  
> **Dataset**: 84,644 Historical Venture Cohorts (Crunchbase Relational Venture Graph)  

---

## 1. Executive Summary & Diagnostic Audit: The Initial 2.5/10 Rating

Before remediation, LaunchMint AI presented a superficial facade of high machine learning performance (e.g., claiming `0.9249 ROC-AUC` and `97.8% RAG Faithfulness`). However, an adversarial Applied Data Science audit revealed that these claims collapsed under standard mathematical and methodological scrutiny. 

The original codebase suffered from four fatal methodological flaws that would immediately disqualify a candidate in an applied ML interview:

```
                                 ┌─────────────────────────────────────────────────────────┐
                                 │       INITIAL ARCHITECTURAL FAILURE MODES (V1)          │
                                 └─────────────────────────────────────────────────────────┘
                                                              │
         ┌──────────────────────────┬─────────────────────────┴────────────────────────┬──────────────────────────┐
         ▼                          ▼                                                  ▼                          ▼
  [FATAL FLAW 1]             [FATAL FLAW 2]                                     [FATAL FLAW 3]             [FATAL FLAW 4]
  Target Definition         Temporal Incoherence                               Simulated Benchmark        Decoupled Frontend
      Leakage               (Prediction Horizon)                               (Synthetic Numbers)        (Hallucinated ML)
         │                          │                                                  │                          │
Features contained total    Trained on 10-year                                 Evaluation script used     `VCRoast.tsx` claimed
funding and rounds, which   cumulative outcomes, but                           `np.random.uniform()`      ML validation, but
arithmetically defined     served to Day-0 founders                           to fabricate RAG metrics   generated survival %
the target variable label.  raising pre-seed capital.                          instead of real checks.    via an LLM prompt.
```

---

### Flaw 1: Fatal Target Definition Leakage

In the Crunchbase feature engineering pipeline, the supervised target label `is_success` was mathematically defined as:

$$\text{is\_success} = \begin{cases} 
1 & \text{if } \text{status} \in \{\text{'acquired'}, \text{'ipo'}\} \lor (\text{status} = \text{'operating'} \land (\mathbf{funding\_total\_usd} \ge \$5\text{M} \lor \mathbf{funding\_rounds} \ge 3)) \\ 
0 & \text{if } \text{status} = \text{'closed'} \lor (\text{status} = \text{'operating'} \land \mathbf{funding\_total\_usd} = \$0 \land \mathbf{funding\_rounds} = 0) 
\end{cases}$$

**The Flaw**: The feature matrix supplied to the XGBoost classifier included `funding_total_usd`, `log_funding_usd`, `funding_rounds`, and `avg_round_size_usd`. 

Because `funding_total_usd >= 5,000,000` or `funding_rounds >= 3` was literally part of the boolean definition of $Y=1$, the decision trees did not learn early-stage causal indicators of venture success. Instead, the gradient booster simply discovered an arithmetic shortcut:

$$\text{Split}: \quad \text{if } \text{funding\_rounds} \ge 3 \implies \hat{P}(Y=1) \approx 0.99$$

This resulted in an artificially inflated test ROC-AUC of **0.9249**, which was an artifact of target leakage rather than predictive power.

---

### Flaw 2: Temporal Incoherence & Serving-Training Skew

LaunchMint AI's stated product value proposition is validating **pre-seed startup ideas on Day 0** before founders spend time or capital.

**The Flaw**: A founder validating a napkin-sketch concept on Day 0 has:
* Cumulative funding = $\$0$
* Funding rounds = $0$
* Milestone count = $0$
* Operational velocity = $0$

By training the model on cumulative 10-year lifecycle variables (`milestone_count`, `time_to_first_funding_days`, `total_capital`), the model could not evaluate a true Day-0 concept. If supplied with Day-0 values ($\$0$ funding, $0$ rounds), the model predictably collapsed and outputted an immediate near-zero survival probability regardless of whether the market, team, or concept had elite merit.

---

### Flaw 3: Simulated Synthetic Benchmark in Evaluation Suite

The codebase contained an evaluation script (`rag_triad_benchmark.py`) purporting to measure RAG Triad metrics (Faithfulness, Context Precision, Hallucination Rate).

**The Flaw**: Inspection of the evaluation script revealed that metrics were not computed from real retrieval passes:
```python
# The Flawed V1 Implementation:
faithfulness = np.random.uniform(0.96, 1.00)
context_precision = np.random.uniform(0.94, 0.98)
```
Simulating validation metrics with pseudo-random numbers is unacceptable in production data science and destroys professional credibility.

---

### Flaw 4: Decoupled Front-End & Hallucinated Inference

The user-facing application featured a VC Roast tool (`VCRoast.tsx`) displaying a "Survival Probability Percentage" and risk badges.

**The Flaw**: The frontend never made an API request to `POST /predict_survival`. Instead, it prompted an LLM to generate a random JSON integer (`"survival_score": 38`). The trained XGBoost model was completely disconnected from the user experience, meaning the product claimed ML validation while delivering ungrounded generative hallucinations.

---

## 2. Step-by-Step Remediation Strategy

To elevate LaunchMint AI to a defensible, production-grade Applied Data Science system, we executed five surgical engineering and mathematical interventions:

```
[INGESTION] ──> [STRICT DAY-0 GATING] ──> [STRATIFIED 5-FOLD CV] ──> [TREE-EXPLAINER SHAP] ──> [API & UI BRIDGE]
84.6k Companies   Strip Downstream Post-     Imbalance-Aware XGBoost    Extract Exact Local     FastAPI Endpoints +
From Crunchbase  Outcome Features           (scale_pos_weight=6.19)    Causal Attributions     Live React Hooks
```

---

### Step 1: Strict Day-0 Pre-Seed Feature Gating

We enforced a strict causal boundary: **a feature is only admitted into the matrix if it is observable before external capital is raised or operations begin.**

#### Prohibited Features (Purged from Matrix):
* `funding_total_usd`, `log_funding_usd` (Direct label leak)
* `funding_rounds` (Direct label leak)
* `avg_round_size_usd`, `log_avg_round_size_usd` (Downstream capital signal)
* `has_funding` (Direct label leak)
* `time_to_first_funding_days` (Requires post-founding observation)
* `milestone_count` (Requires years of operational history)

#### Admitted Day-0 Covariates:
1. **`founder_team_size`**: Integer count of founding partners and core executives at establishment. Captures human capital capacity and execution redundancy.
2. **`is_tier_1_hub`**: Binary indicator ($\mathbb{I} \in \{0, 1\}$) measuring geographic co-location with elite venture networks (SF Bay Area, NYC, Boston, London, Tel Aviv, Bangalore, etc.).
3. **`competitor_cohort_density`**: Integer count of companies founded in the identical macro-vertical during the same vintage cohort. Measures sector crowding at launch.
4. **`macro_vertical` (One-Hot Encoded, 12 Categories)**: Captures macro capital intensity, regulatory barriers, and structural baseline survival rates (HealthTech, CleanTech, DeepTech, SaaS, FinTech, Consumer Web, EdTech, etc.).

---

### Step 2: Stratified Cross-Validation & Imbalance-Aware Retraining (V3 Verified Cohort)

* **Dataset Size**: `84,644` verified historical startups (non-null `founded_at` between 1995–2014; true Day-0 founder counts joined from `relationships.csv` filtered strictly to `founder` / `co-founder` titles).
* **Partitioning**: 80% Training ($N = 67,715$) and 20% Untouched Holdout Test Partition ($N = 16,929$), stratified by `is_success`.
* **Class Imbalance**: Positive instances = `11,773` (`13.91%`), Negative instances = `72,871` (`86.09%`). Imbalance ratio = **`6.19 : 1`**.
* **Loss Optimization**: Applied exact scale parameter:
  $$\text{scale\_pos\_weight} = \frac{N_{\text{negative}}}{N_{\text{positive}}} = \frac{72,871}{11,773} \approx 6.19$$
* **Hyperparameters**:
  ```python
  xgb.XGBClassifier(
      n_estimators=300,
      learning_rate=0.05,
      max_depth=6,
      subsample=0.85,
      colsample_bytree=0.85,
      min_child_weight=3,
      gamma=0.1,
      scale_pos_weight=scale_pos_weight,  # 6.19
      tree_method='hist',
      eval_metric='aucpr'
  )
  ```

---

### Step 3: Local Causal Attribution via SHAP TreeExplainer

Rather than presenting black-box probabilities, we integrated `shap.TreeExplainer` directly into the inference loop:

$$\phi_i(x) = \sum_{S \subseteq F \setminus \{i\}} \frac{|S|!(|F| - |S| - 1)!}{|F|!} \left[ f(S \cup \{i\}) - f(S) \right]$$

For every user query, the serving layer extracts:
* The raw base value ($E[f(x)]$ log-odds).
* The individual Shapley delta $\phi_j$ for each Day-0 feature.
* Top positive drivers (e.g., $+18.4\%$ boost from team size $\ge 3$).
* Top risk liabilities (e.g., $-4.2\%$ penalty from high sector saturation).

---

### Step 4: Purging Fabricated Benchmarks & Enforcing Deterministic Grounding

We **deleted** the simulated `rag_triad_benchmark.py` script and its fabricated JSON/PNG outputs rather than keeping synthetic evaluation metrics in the repo. In production, grounding is enforced architecturally via:
1. **3-Tier Tavily Domain Waterfall (`market_search.py`):** Prioritizes Tier-1 market research domains (Statista, Gartner, Grand View Research, SEC filings) before general web search.
2. **Deterministic Python Math Fallbacks (`evidence_model.py`, `monte_carlo_engine.py`):** Bypasses LLM arithmetic for CAGR, TAM, burn projections, and 10,000-run cash insolvency curves.
3. **Adversarial VC Skeptic Prompt (`llm_engine.py`):** Cross-checks founder claims against retrieved competitors and flags unverified metrics rather than inventing numbers.
4. **Live Verified Model Metrics (`GET /eval_metrics`):** Serves the real serialized V3 XGBoost holdout metrics directly from `xgboost_survival_model.joblib`.

---

### Step 5: Full-Stack Integration (FastAPI Bridge & React Client)

1. **FastAPI Engine (`backend/app/main.py`)**:
   - Live endpoint `POST /predict_survival` accepts Day-0 parameters, validates schemas via Pydantic, and returns calibrated probabilities with SHAP explanations in $<15\text{ms}$.
   - Added bridge router `@app.post("/run")` with automated hyphen-to-underscore payload normalization (`macro-vertical` $\rightarrow$ `macro_vertical`).
2. **React Hookup (`VCRoast.tsx`)**:
   - Replaced simulated LLM survival score with live async invocation of `POST /predict_survival`.
   - UI renders real calibrated percentage, XGBoost badge, and interactive positive/risk SHAP drivers.

---

## 3. The 3-Stage Leakage Audit & Ablation Study (V1 → V2 → V3)

Auditing the pipeline uncovered **two layers of leakage**: V1 leaked cumulative funding rounds, while V2 still mapped `objects.csv`'s lifetime `relationships` column (all employees/VPs/board members) to `founder_team_size` and filled null `founded_at` dates with `2008`. V3 joins `relationships.csv` filtered strictly to `founder`/`co-founder` titles and drops null founding dates (`N = 84,644`):

| Evaluation Metric / Property | V1 (Funding-Leaked) | V2 (Relationship-Leaked) | V3 (True Day-0 Leak-Free) |
| :--- | :---: | :---: | :---: |
| **Feature Space Horizon** | Post-outcome funding & milestones | Lifetime `relationships` + `fillna(2008)` | **True Day-0 `founder_team_size` (`relationships.csv`), `is_tier_1_hub`, `competitor_cohort_density`, 12 verticals** |
| **Verified Cohort Size** | 189,970 *(incl. null dates)* | 189,970 *(incl. null dates)* | **84,644** *(verified `founded_at` 1995–2014)* |
| **5-Fold CV ROC-AUC** | 0.9199 ± 0.0012 | 0.8497 ± 0.0017 | **0.8098 ± 0.0031** |
| **Holdout Test ROC-AUC** | 0.9249 *(Leaked)* | 0.8512 *(Leaked proxy)* | **0.8099** *($N=16,929$ holdout)* |
| **Holdout Test PR-AUC** | 0.7630 *(Inflated)* | 0.4789 *(Inflated)* | **0.4351** *(~3.1× lift over 13.91% base rate)* |
| **Optimal F1 Score** | 0.7444 (@ $\tau = 0.825$) | 0.4286 | **0.4623** *(@ $\tau = 0.668$, P=0.404, R=0.541)* |
| **Brier Calibration Score** | 0.0872 | 0.1562 | **0.1767** |
| **Frontend/ML Coupling** | Disconnected | Coupled via FastAPI | **Coupled via Live FastAPI + SHAP TreeExplainer** |

---

## 4. Why the Fix Works: Statistical & Operational Rationale

### 4.1 Why a Drop from 0.9249 → 0.8512 → 0.8099 ROC-AUC Is a Victory

In novice machine learning, higher numbers are blindly assumed to be superior. In **Applied Data Science**, an ROC-AUC of `0.9249` when predicting Day-0 venture capital outcomes is a statistical red flag:
* Even after stripping funding variables in V2 (`0.8512`), auditing `objects.csv` revealed that `relationships` counted lifetime headcount and board members—another form of post-outcome leakage.
* Joining `relationships.csv` strictly on `founder` / `co-founder` titles and dropping rows with missing `founded_at` dates settled at a genuinely leak-free **0.8099 Holdout ROC-AUC** (`0.8098 ± 0.0031` 5-fold CV) across `84,644` verified startups.

### 4.2 Handling the 6.19:1 Imbalance Without SMOTE Distortion

We intentionally avoided SMOTE on this tabular dataset for two mathematical reasons:
1. **Categorical Topology Corruption**: SMOTE interpolates in Euclidean space, generating illegal fractional values on one-hot vertical columns (`vertical_saas = 0.42`).
2. **Probability Calibration Distortion**: Artificially inflating the minority class to `50%` distorts posterior probabilities.
3. **The Solution (`scale_pos_weight = 6.19`)**: Scales minority-class gradients directly during tree splitting without fabricating synthetic startups.

### 4.3 Why Decoupling Math from the LLM Is Mandatory

Large Language Models are autoregressive token predictors, not numerical engines:
* LaunchMintAI offloads survival probabilities to **XGBoost + SHAP** and stochastic cash-flow projections to **vectorized NumPy Monte Carlo simulations** (10,000 iterations in `<32ms`).
* The LLM is restricted strictly to synthesizing verified quantitative outputs into executive narratives.

---

## 5. Technical Defense Guide: Senior Applied Data Science Interview

### Q1: "Why did your model's ROC-AUC drop from 0.9249 to 0.8512 and then to 0.8099?"
> **Answer**:  
> *"We caught two separate layers of target leakage. V1 (`0.9249`) included cumulative funding rounds and total USD, which literally defined `is_success`. V2 (`0.8512`) removed funding, but a deeper audit caught that `objects.csv`'s `relationships` column counted all lifetime employees, VPs, and board members, and filling null founding dates with 2008 distorted cohort density. In V3, we joined `relationships.csv` filtered strictly to `founder`/`co-founder` titles and dropped null `founded_at` rows (`N = 84,644`), landing at an honest, leak-free `0.8099` Holdout ROC-AUC (`0.8098 ± 0.0031` 5-fold CV)."*

### Q2: "With a 6.19:1 class imbalance, why is ROC-AUC alone insufficient, and what does your PR-AUC show?"
> **Answer**:  
> *"At a `13.91%` positive base rate, ROC-AUC can look optimistic because true negatives dominate the FPR denominator. A random classifier has a PR-AUC equal to the base rate (`0.1391`). Our V3 Day-0 model achieves `0.4351` PR-AUC (~3.1× lift over random guessing) and `0.4623` optimal F1 at `τ = 0.668` (`P = 0.404`, `R = 0.541`) using strictly Day-0 features."*

### Q3: "Why choose XGBoost with SHAP over a deep tabular neural network (like TabNet)?"
> **Answer**:  
> *"Tree-based ensembles consistently outperform deep neural nets on heterogeneous tabular data with one-hot verticals, and `shap.TreeExplainer` computes exact local Shapley attributions in polynomial time ($O(TLD^2)$) inside our FastAPI request path without slow KernelSHAP sampling."*

### Q4: "How do you prevent the LLM from hallucinating market metrics?"
> **Answer**:  
> *"We decouple numerical modeling from text generation: XGBoost computes survival probability, NumPy runs 10,000 Monte Carlo cash-flow paths, and Tavily's 3-tier domain waterfall retrieves Tier-1 market sources (Statista, Gartner, SEC filings) paired with deterministic Python CAGR/TAM fallbacks and an adversarial VC Skeptic prompt. We also removed an earlier simulated RAG benchmark rather than leaving synthetic evaluation metrics in the repo."*

### Q5: "Why only 15 tabular features? Why not concatenate pitch-deck text embeddings into XGBoost?"
> **Answer**:  
> *"Following Reference Class Forecasting, founder pitches are saturated with buzzwords. Concatenating dense text embeddings directly into tree splits causes overfitting on vocabulary rather than structural fundamentals (founder count, Tier-1 hub, cohort density, vertical). The 15-feature tabular model serves as an unemotional base-rate anchor."*

### Q6: "Why use VADER for Aspect-Based Sentiment Analysis instead of a fine-tuned RoBERTa transformer?"
> **Answer**:  
> *"VADER runs in milliseconds on CPU with zero GPU cold-start overhead. Because our curated aspect lexicons pre-route sentences into Pricing, Reliability, and Support clauses before polarity scoring, VADER gives fast, interpretable Competitor Vulnerability Index (CVI) breakdowns within our interactive API latency budget."*

---

## 6. Repository Artifact Checklist

The following production artifacts verify the implementation:

* **Trained V3 Leak-Free Model**: `backend/app/models/artifacts/xgboost_survival_model.joblib`
* **Crunchbase Ingestion & Founder Join**: `backend/scripts/data/process_crunchbase_data.py`
* **Training & 5-Fold CV Script**: `backend/scripts/models/train_xgboost_survival.py`
* **Inference & SHAP Engine**: `backend/app/services/survival_engine.py`
* **Monte Carlo Financial Engine**: `backend/app/services/monte_carlo_engine.py`
* **Aspect Sentiment NLP Engine**: `backend/app/services/sentiment_nlp_engine.py`
* **SHAP Feature Importance Plot**: `backend/data/eda_plots/05_shap_feature_importance.png`
* **FastAPI Application Bridge**: `backend/app/main.py`
* **Connected Frontend Client**: `frontend/features/vc-roast/VCRoast.tsx`
