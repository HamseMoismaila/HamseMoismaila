<div align="center">

# Hamse Mohamed Ismail

**Applied ML · Data Systems · Decision Support**  
<sub>B.Sc. (Hons) Computer Science (Data Science) · Nilai University, Malaysia</sub>

*Building reproducible pipelines, spatial ML models, and glass-box decision systems for real-world data.*

</div>

---

## Focus Areas

| Area | Scope |
| :--- | :--- |
| **GeoAI & Spatio-Temporal ML** | Multi-temporal Earth Observation (Sentinel-2 STAC COGs, GEE), terrain hydrology (`pysheds` D8), Uber H3 indexing, and spatial `GroupKFold` modeling. |
| **Multi-Agent LLM Reliability** | Controlled ablations of context isolation vs. verification gating, error propagation analysis, and counterfactual evaluation harnesses. |
| **Knowledge Graphs & RAG** | Multilingual knowledge graphs and hybrid GraphRAG architectures for grounded, citation-faithful retrieval. |
| **Supply Chain & Forecasting** | Multi-horizon time-series forecasting, stochastic safety-stock optimization, FEFO expiry control, and CRN discrete-event simulation. |

---

## Featured Systems

| Project | Type | Summary | Stack |
| :--- | :--- | :--- | :--- |
| **[SahanAI_Hargeisa](https://github.com/HamseMoismaila/SahanAI_Hargeisa)** | `Research` | Multi-temporal Sentinel-2 L2A STAC COGs ($\Delta\text{NDBI}$), NASA SRTM D8 hydrology, 39 Uber H3 Res-8 hexagons, 3-Fold Spatial `GroupKFold` XGBoost, and FastAPI + CesiumJS 3D WebGIS for urban sprawl and flash-flood exposure. | `Python` `GEE/STAC` `Uber H3` `XGBoost` `CesiumJS` |
| **[IsoBench](https://github.com/HamseMoismaila/IsoBench)** | `Working Paper` | Zero-dependency Python evaluation harness and 75-question parametrically blinded counterfactual dataset ($P(\text{Knowledge}\mid\text{Pretraining})=0$) decoupling context isolation from verification gating in multi-agent LLMs. | `Python` `Multi-Agent LLMs` `RAG` `Eval` |
| **[QuranGraph](https://github.com/HamseMoismaila/QuranGraph)** | `Benchmark` | Multilingual knowledge graph and hybrid GraphRAG baseline for cross-lingual, low-resource text retrieval. | `Python` `GraphRAG` `SQLite` `NLP` |
| **[AirScope-MY](https://github.com/HamseMoismaila/AirScope-MY)** | `QA & Explorer` | 6-stage telemetry QA, roving station/coordinate jitter diagnostics, multivariate dispersion ANOVA, and zero-dependency SVG/JS spatial explorer for Peninsular Malaysia air quality. | `Python` `SciPy` `Spatial QA` `SVG/JS` |
| **[PharmaFlow-DSS](https://github.com/HamseMoismaila/PharmaFlow-DSS)** | `B.Sc. Thesis` | Pharmaceutical demand forecasting, combined-variance safety stock ($SS$/$ROP$), FEFO expiry risk matrix, and $N=30$ CRN policy simulation built on Odoo ERP exports. | `Python` `FastAPI` `DuckDB` `React` `TypeScript` |
| **[ChurnLens-ML](https://github.com/HamseMoismaila/ChurnLens-ML)** | `ML Pipeline` | End-to-end telecom subscriber retention, unsupervised K-Means segmentation, and PCA subspace compression pipeline. | `Python` `Scikit-learn` `Pandas` |

---

## Validation & Engineering Standards

| Stage | Practice |
| :--- | :--- |
| **Data Quality** | Schema checks, null/jitter diagnostics, and outlier audits before modeling (`AirScope-MY`, `PharmaFlow-DSS`). |
| **Leakage Control** | Rolling-origin time splits and spatial `GroupKFold` instead of random splits on correlated data (`SahanAI_Hargeisa`). |
| **Statistical Rigor** | Paired exact tests, bootstrap 95% confidence intervals, and Common Random Numbers ($N = 30$) simulations (`IsoBench`, `PharmaFlow-DSS`). |
| **Reproducibility** | Versioned configs, deterministic seeds, DuckDB/SQLite pipelines, and runnable test suites. |
| **Interpretability** | Glass-box baselines and explicit error analysis before increasing model complexity. |

---

## Technical Stack

**Languages & Data**  
![Python](https://img.shields.io/badge/Python-0F172A?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-0F172A?style=flat-square&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-0F172A?style=flat-square&logo=duckdb&logoColor=FFF000)
![Pandas](https://img.shields.io/badge/Pandas-0F172A?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-0F172A?style=flat-square&logo=numpy&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-0F172A?style=flat-square&logo=apachespark&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-0F172A?style=flat-square&logo=googlebigquery&logoColor=white)

**ML, Evaluation & GeoAI**  
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1E293B?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-1E293B?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-1E293B?style=flat-square&logo=pytorch&logoColor=white)
![GEE](https://img.shields.io/badge/Google_Earth_Engine-1E293B?style=flat-square&logo=googleearth&logoColor=white)
![GeoPandas](https://img.shields.io/badge/GeoPandas-1E293B?style=flat-square)
![GraphRAG](https://img.shields.io/badge/GraphRAG-1E293B?style=flat-square)

**Engineering & Apps**  
![FastAPI](https://img.shields.io/badge/FastAPI-334155?style=flat-square&logo=fastapi&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-334155?style=flat-square&logo=dbt&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-334155?style=flat-square&logo=apacheairflow&logoColor=white)
![React](https://img.shields.io/badge/React-334155?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-334155?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-334155?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-334155?style=flat-square&logo=git&logoColor=white)

---

## Honours & References

- **Honour:** 2nd Place — R2T2 Mission to Mars (Asia) Robotics Competition (2025), Nilai University Robotics Team
- **Data & Pipelines:** [duckdb/duckdb](https://github.com/duckdb/duckdb) · [dbt-labs/dbt-core](https://github.com/dbt-labs/dbt-core) · [DataTalksClub/data-engineering-zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) · [tiangolo/fastapi](https://github.com/tiangolo/fastapi)
- **Forecasting & ML:** [dmlc/xgboost](https://github.com/dmlc/xgboost) · [Nixtla/statsforecast](https://github.com/Nixtla/statsforecast) · [facebook/prophet](https://github.com/facebook/prophet)
- **Agents & Retrieval:** [google/adk-python](https://github.com/google/adk-python) · [microsoft/graphrag](https://github.com/microsoft/graphrag) · [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)

---

<div align="center">
  <sub>Applied ML · Reproducible Data Systems · Open to research and engineering collaboration</sub>
</div>
