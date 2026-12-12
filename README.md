<h1 align="center">Hi, I'm Hamse 👋</h1>
<p align="center">
  <strong>Building Data-Driven Systems · Applied ML, Pipelines & Decision Support</strong><br/>
  <sub>B.Sc. (Hons) Computer Science (Data Science) · Nilai University, Malaysia</sub><br/>
  <em>Turning messy ERP exports, 40% null columns, and 90-day supply chain delays into decisions that actually hold up.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Data_Cleaning-80%25_of_my_life-0C3B66?style=flat-square" alt="Data Cleaning" />
  <img src="https://img.shields.io/badge/Modeling-15%25-2F8F7F?style=flat-square" alt="Modeling" />
  <img src="https://img.shields.io/badge/Explaining_Why_MAPE_Exploded-5%25-475569?style=flat-square" alt="MAPE" />
</p>

---

### `SELECT * FROM hamse WHERE status = 'building';`

```sql
SELECT
  name,
  focus,
  current_obsession,
  allergic_to
FROM builders
WHERE github = 'HamseMoismaila';
```

```text
+-----------------------+-------------------------------------------------------+
| field                 | value                                                 |
+-----------------------+-------------------------------------------------------+
| name                  | Hamse Mohamed Ismail                                  |
| focus                 | Applied ML, Data Pipelines, Decision Support Systems  |
| current_obsession     | Time-series forecasting, DuckDB, GraphRAG, Geospatial |
| allergic_to           | SELECT *, silent NaNs, and "final_v2_REAL_final.xlsx" |
| glass_box_rule        | If I can't explain the math, it doesn't ship          |
+-----------------------+-------------------------------------------------------+
```

---

### What I Actually Do

- **Rescuing data from spreadsheets:** Moving real-world operational records out of manual Excel files and passive ERPs into **DuckDB**, **SQL**, **FastAPI**, and reproducible ML pipelines.
- **Building glass-box decision systems:** Because *"the black-box model said so"* is not a valid reason to order \$80,000 of essential medicines on a 90-day sea freight lead time.
- **Designing for emerging-market reality:** Modeling intermittent demand, right-skewed port delays, low-resource retrieval, and geospatial intelligence where textbook assumptions break on day one.
- **Testing before flexing:** Rolling-origin validation, Common Random Numbers ($N = 30$) simulations, and 95% confidence intervals — no random `train_test_split` on time series here.

---

### Research Interests

- **GeoAI & Spatio-Temporal Urban Analytics:** Multi-temporal Earth Observation (Sentinel-2 STAC COGs, GEE), hydrodynamic terrain routing (`pysheds` D8), hierarchical Uber H3 DGGS indexing, and spatial `GroupKFold` machine learning (`Sahan AI`, `AirScope-MY`).
- **Multi-Agent LLM Reliability & Context Isolation:** Controlled ablation of context isolation vs. verification gating, cascading error propagation, and parametrically blinded counterfactual evaluation (`IsoBench`).
- **Knowledge Graphs & Low-Resource Retrieval:** Multilingual knowledge graphs and hybrid GraphRAG architectures for grounded, citation-faithful retrieval (`QuranGraph`).
- **Healthcare & Supply Chain Decision Support:** Multi-horizon time-series forecasting, stochastic inventory optimization under lead-time uncertainty, and perishable (FEFO) control in emerging markets (`PharmaFlow-DSS`).
- **Trustworthy & Glass-Box AI Systems:** Interpretable models, rigorous out-of-sample evaluation, and simulation-backed benchmarking (`N = 30` CRN).

---

### Featured Systems

| Project | Domain | Type | What It Does | Stack |
| :--- | :--- | :--- | :--- | :--- |
| **[SahanAI_Hargeisa](https://github.com/HamseMoismaila/SahanAI_Hargeisa)** | GeoAI & Spatio-Temporal ML | `Research` | Multi-temporal Sentinel-2 L2A STAC COGs ($\Delta\text{NDBI}$), NASA SRTM D8 hydrology, 39 Uber H3 Res-8 hexagons, 3-Fold Spatial `GroupKFold` XGBoost, and FastAPI + CesiumJS 3D WebGIS for urban sprawl and flash-flood exposure. | `Python` `GEE/STAC` `Uber H3` `XGBoost` `CesiumJS` |
| **[IsoBench](https://github.com/HamseMoismaila/IsoBench)** | Multi-Agent LLM Eval | `Working Paper` | Zero-dependency Python evaluation harness and 75-question parametrically blinded counterfactual dataset ($P(\text{Knowledge}\mid\text{Pretraining})=0$) decoupling context isolation from verification gating in multi-agent LLMs. | `Python` `Multi-Agent LLMs` `RAG` `Eval` |
| **[QuranGraph](https://github.com/HamseMoismaila/QuranGraph)** | Knowledge Graphs / RAG | `Benchmark` | Multilingual Knowledge Graph and Hybrid GraphRAG baseline for cross-lingual, low-resource text retrieval. | `Python` `GraphRAG` `SQLite` `NLP` |
| **[AirScope-MY](https://github.com/HamseMoismaila/AirScope-MY)** | Spatial Telemetry & Env QA | `QA & Explorer` | 6-stage telemetry QA, roving station/coordinate jitter diagnostics, multivariate dispersion ANOVA, and zero-dependency SVG/JS spatial explorer for Peninsular Malaysia air quality. | `Python` `SciPy` `Spatial QA` `SVG/JS` |
| **[PharmaFlow-DSS](https://github.com/HamseMoismaila/PharmaFlow-DSS)** | Healthcare Supply Chain | `B.Sc. Thesis` | Data-driven pharmaceutical forecasting, combined-variance safety stock ($SS$/$ROP$), FEFO expiry risk matrix, and $N=30$ CRN policy simulation on top of Odoo ERP exports. | `Python` `FastAPI` `DuckDB` `React` `TypeScript` |
| **[ChurnLens-ML](https://github.com/HamseMoismaila/ChurnLens-ML)** | Predictive Analytics | `ML Pipeline` | End-to-end telecom subscriber retention, unsupervised K-Means segmentation, and PCA subspace compression pipeline. | `Python` `Scikit-learn` `Pandas` |

---

### How I Validate & Ship

Every project follows the same baseline discipline before anything leaves my machine:

| Stage | Practice |
| :--- | :--- |
| **Data Quality** | Schema checks, null/jitter diagnostics & outlier audits before modeling (`AirScope-MY`, `PharmaFlow-DSS`) |
| **Leakage Control** | Rolling-origin time splits & spatial `GroupKFold` — never random splits on correlated data (`SahanAI_Hargeisa`) |
| **Statistical Rigor** | Paired exact tests, bootstrap 95% CIs & Common Random Numbers ($N = 30$) simulations (`IsoBench`, `PharmaFlow-DSS`) |
| **Reproducibility** | Versioned configs, deterministic seeds, DuckDB/SQLite pipelines & runnable test suites |
| **Explainability** | Glass-box baselines and error analysis before scaling model complexity |

---

### Top Engineering, Data & AI Repos I Follow

Curated open-source projects and engineering references that shape how I build:

- **Data & Pipelines:** [duckdb/duckdb](https://github.com/duckdb/duckdb) · [dbt-labs/dbt-core](https://github.com/dbt-labs/dbt-core) · [DataTalksClub/data-engineering-zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) · [tiangolo/fastapi](https://github.com/tiangolo/fastapi)
- **Forecasting & Applied ML:** [dmlc/xgboost](https://github.com/dmlc/xgboost) · [facebook/prophet](https://github.com/facebook/prophet) · [Nixtla/statsforecast](https://github.com/Nixtla/statsforecast)
- **Agentic AI & Knowledge Graphs:** [google/adk-python](https://github.com/google/adk-python) · [microsoft/graphrag](https://github.com/microsoft/graphrag) · [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)

---

### Stack & Tools

<p>
  <img src="https://img.shields.io/badge/Python-0C3B66?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-0C3B66?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/DuckDB-1E293B?style=flat-square&logo=duckdb&logoColor=FFF000" />
  <img src="https://img.shields.io/badge/Pandas-0C3B66?style=flat-square&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-0C3B66?style=flat-square&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-2F8F7F?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/XGBoost-2F8F7F?style=flat-square" />
  <img src="https://img.shields.io/badge/FastAPI-2F8F7F?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/PySpark-1E293B?style=flat-square&logo=apachespark&logoColor=white" />
  <img src="https://img.shields.io/badge/BigQuery-1E293B?style=flat-square&logo=googlebigquery&logoColor=white" />
  <img src="https://img.shields.io/badge/Airflow-1E293B?style=flat-square&logo=apacheairflow&logoColor=white" />
  <img src="https://img.shields.io/badge/dbt-1E293B?style=flat-square&logo=dbt&logoColor=white" />
  <img src="https://img.shields.io/badge/React-334155?style=flat-square&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-334155?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-334155?style=flat-square&logo=docker&logoColor=white" />
</p>

---

### Laws of Data I Live By

1. **Torture the data long enough and it will confess to anything** — so always use out-of-sample validation.
2. **A clean pipeline beats a fancy model** on broken inputs every single time.
3. **Never trust a 99.8% accuracy score** until you check for target leakage.
4. **If your dashboard needs a 20-minute explanation**, it's not a decision support system — it's modern art.

---

### 5 Stages of Debugging a Broken Pipeline

1. **Denial:** *"The model is fine, maybe the real world just drifted."*
2. **Anger:** *"Who put `'N/A'`, `'null'`, and `' '` in the same float column?"*
3. **Bargaining:** *"If I `dropna()` quietly, maybe nobody notices."*
4. **Depression:** *"Why is validation $R^2 = -4.2$?"*
5. **Acceptance:** *It was a timezone bug the entire time.*

---

<p align="center">
  <sub>Open to data, applied ML, and healthcare/supply-chain collaborations · <code>--no-nulls-left-behind</code></sub>
</p>
