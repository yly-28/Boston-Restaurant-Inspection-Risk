# Boston Restaurant Inspection Risk

**An end-to-end analytics pipeline on Google Cloud that ranks Boston food establishments by their risk of a critical violation at the next routine inspection, and explains each ranking with cited, human-reviewed AI summaries.**

Team project for *BA882 Deploying Analytics Pipelines* (Boston University, Fall 2026). The city inspects thousands of restaurants with a limited staff. We built a pipeline that pulls the City of Boston's open data every day, models it in BigQuery with dbt, scores every active establishment each week with an XGBoost model, and uses an LLM to tag violation themes and write short inspection summaries. A Streamlit dashboard brings it together. Chicago's [food inspection model](https://github.com/Chicago/food-inspections-evaluation) is the precedent.

**Stack:** Airflow (Astronomer) · Google Cloud Storage · BigQuery · dbt · XGBoost / scikit-learn · MLflow · Gemini · Streamlit · GitHub Actions

> This repository is a portfolio copy of the team repository [kaihungtran/ba882-boston-inspections](https://github.com/kaihungtran/ba882-boston-inspections), taken at its final state (commit `c1778ac`, Dec 8 2026). Commit history, issues and pull requests are in the original.

## Contents

- [Results at a glance](#results-at-a-glance)
- [Architecture](#architecture)
- [Dashboard](#dashboard)
- [Machine learning](#machine-learning)
- [Generative AI](#generative-ai)
- [Repository layout](#repository-layout)
- [Running it](#running-it)
- [Team](#team)

## Results at a glance

| | |
|---|---|
| **Data** | 3 live sources from data.boston.gov: about 195,000 inspections and 840,000 violation records since 2006, 2.2 million 311 requests since 2019, and the active license list |
| **Pipeline** | 3 Airflow DAGs on Astronomer (daily ingest, weekly GenAI refresh, weekly scoring); dbt raw → staging → intermediate → marts with data tests; CI runs `ruff` and `dbt parse` on every pull request |
| **Risk model** | XGBoost, calibrated. On a held-out year: ROC AUC 0.72. Visiting the riskiest 20% finds **39% of critical violations**, against 32% for the best simple rule and 20% for a random order |
| **Theme tags** | 454 distinct violation descriptions sorted into 6 themes. **79.5% accuracy** against 200 hand-labeled descriptions (macro F1 0.81) |
| **Summaries** | Each sentence must cite a field of the inspection record. Of 20 high-risk restaurants, 18 passed the automatic citation check and 16 were approved by a person; only approved summaries are shown |
| **App** | 6-page Streamlit dashboard on Streamlit Community Cloud, reading BigQuery directly |

## Architecture

```mermaid
flowchart LR
    subgraph SRC["data.boston.gov (CKAN API)"]
        S1[Food inspections]
        S2["311 requests<br/>(legacy + new system)"]
        S3[Food licenses]
    end

    subgraph AF["Airflow on Astronomer"]
        D1["raw_api_ingest<br/>daily 7:30 ET"]
        D2["genai_weekly_refresh<br/>Mon 9:00 ET"]
        D3["ml_weekly_scoring<br/>Mon 10:00 ET"]
    end

    GCS[("GCS landing bucket<br/>raw JSON by load date")]

    subgraph BQ["BigQuery"]
        RAW[(raw)]
        STG[(staging)]
        INT[(intermediate)]
        MART[("marts<br/>fct_inspections · fct_violations<br/>dim_establishment · dim_neighborhood")]
        ML[("ml_risk_scores")]
        GEN[("genai<br/>theme tags · theme features · summaries")]
    end

    LLM{{Gemini}}
    APP["Streamlit dashboard"]

    S1 & S2 & S3 --> D1 --> GCS --> RAW
    RAW -- dbt --> STG -- dbt --> INT -- dbt --> MART
    MART --> D3 --> ML
    MART --> D2 --> GEN
    D2 <-.-> LLM
    MART & ML & GEN --> APP
```

| Layer | What happens | Code |
|---|---|---|
| **Ingest** | `raw_api_ingest` pages through the CKAN API for each source, writes raw JSON to GCS (one folder per load date) and loads it into `raw` tables, keeping every value as text. Each source is its own extract → load pair, so one failure doesn't block the others. | [`airflow/`](airflow/) |
| **Warehouse** | dbt cleans and types the raw data (`stg_`), matches inspections to licenses, unions the old and new 311 systems and maps everything to neighborhoods (`int_`), then builds the marts. History features for each inspection use only earlier inspections, and a dbt test checks for leakage. | [`dbt/`](dbt/), [`docs/data_model.md`](docs/data_model.md) |
| **Machine learning** | `ml_weekly_scoring` rebuilds features from the marts and writes a probability, rank, High / Medium / Low tier and up to three plain-English reasons per active license. | [`ml/`](ml/) |
| **Generative AI** | `genai_weekly_refresh` tags any new violation descriptions, rebuilds per-inspection theme features and leaves new summaries pending human review. | [`genai/`](genai/) |
| **App** | Streamlit reads the marts, the risk scores and the approved summaries. All SQL lives in one file and results are cached for an hour. | [`app/`](app/) |

dbt was run by hand against the shared `marts` dataset (`dbt build --target prod`); scheduling it from Airflow was still open when the course ended.

## Dashboard

The dashboard was deployed on Streamlit Community Cloud: [live app](https://ba882-boston-inspections-fylcwbuxmeahmjpmi5hg5k.streamlit.app/). It may take a minute to wake up, and it reads the team's GCP project, so it may go offline after the course. Screenshots below were taken on Dec 14 2026; the red banner is the app's own freshness check, which flags that the marts were last rebuilt on Dec 6.

**Restaurant risk scores.** The map, the ranked list and a lookup for any active license. The lookup shows the model's reasons and, if a person approved one, the AI summary of recent inspections.

![Restaurant risk scores page](docs/images/risk_page.png)

**AI inspection summary with citations.** Every sentence names the inspection date and the field it rests on (a result code or the inspector's own words). "What each sentence cites" shows the evidence.

![Inspection summary with citations](docs/images/genai_summary_lookup.png)

<table>
  <tr>
    <td width="50%"><b>Pass/fail trends</b><br>Monthly fail rate and volume by license category, with or without follow-up visits.<br><img src="docs/images/trends.png" alt="Pass/fail trends"></td>
    <td width="50%"><b>Results by neighborhood</b><br>Fail rate by neighborhood on a map, with a table of counts.<br><img src="docs/images/neighborhoods.png" alt="Results by neighborhood"></td>
  </tr>
  <tr>
    <td width="50%"><b>Food-safety 311</b><br>Rodent, sanitation and food complaints from both 311 systems, by month and neighborhood.<br><img src="docs/images/complaints_311.png" alt="Food-safety 311 complaints"></td>
    <td width="50%"><b>Top violations</b><br>The most common violation types in a chosen period.<br><img src="docs/images/violations.png" alt="Top violations"></td>
  </tr>
  <tr>
    <td width="50%"><b>Data freshness</b><br>When each source was last loaded, row counts and date coverage.<br><img src="docs/images/freshness.png" alt="Data freshness"></td>
    <td width="50%"></td>
  </tr>
</table>

## Machine learning

**Question:** will an establishment's next *routine* inspection record at least one critical (`***`) violation? Full details are in the [model card](ml/MODEL_CARD.md).

- **Data:** 120,762 routine inspections from 2006 to Oct 2026. Follow-up visits are kept as history but not used as targets.
- **Split by time, never at random:** train before Oct 2024, validate on Oct 2024 to Oct 2025 (all model choices), test on Oct 2025 to Oct 2026 (scored once).
- **Features (30):** the establishment's own history (21), area signals within 250 m such as rodent 311 calls and neighbors' critical rate (7), license category and neighborhood (2). Every feature uses only information from before the inspection date.
- **Model:** XGBoost, chosen over logistic regression and scikit-learn gradient boosting on validation PR AUC, with Platt calibration. Runs are logged to a local MLflow store.

Test year (Oct 2025 to Oct 2026, base rate 23.8%):

| Model | ROC AUC | PR AUC | Precision, top 20% | Recall, top 20% |
|---|---|---|---|---|
| Rule: critical violations at last routine visit | 0.613 | 0.312 | 41.1% | 34.5% |
| Logistic regression | 0.696 | 0.405 | 42.6% | 35.7% |
| Gradient boosting (scikit-learn) | 0.710 | 0.425 | 45.3% | 38.0% |
| **XGBoost, calibrated (final)** | **0.721** | **0.431** | **46.8%** | **39.2%** |

<img src="reports/figures/phase2_fig1_gains.png" alt="Cumulative gains: the risk model finds 39% of critical violations in the top 20%" width="640">

More figures (calibration, feature importance, experiments) are in [`reports/figures/`](reports/figures/).

## Generative AI

Three pieces, all with versioned prompts, cached results and a human check before anything reaches the app. Details in [`genai/README.md`](genai/README.md).

**1. Violation theme tags** ([`genai/src/tagging_job.py`](genai/src/tagging_job.py))
- About 830,000 non-empty violation rows reduce to **454 distinct descriptions** once whitespace and case are normalized, so each description is tagged once and cached.
- Six themes: `temperature_control`, `pest_control`, `personal_hygiene`, `cleanliness`, `facilities`, `other`. Written rules are in [`genai/tag_labeling_guide.md`](genai/tag_labeling_guide.md).
- 14 descriptions that can't be judged from the title alone (17.9% of rows) get a fixed theme from an [override table](genai/prompts/tagging_v2_overrides.csv). The other 440 are tagged by `gemini-3.1-flash-lite` with [prompt v2](genai/prompts/tagging_v2.txt).
- **Evaluation:** a frozen sample of 200 descriptions (the 100 most frequent plus 100 drawn at random from the rest), labeled blind by a person. Accuracy 79.5% (78.1% for the model alone, excluding overrides), 79.8% weighted by violation rows, macro F1 0.81. Recall is lowest for personal hygiene (57%) and cleanliness (60%). Of the 41 errors, 29 were cases where the human label departed from the written rules; [error analysis](genai/outputs/tag-eval/error_analysis_v2.md). The labels come from a single annotator, which is the main limitation.

**2. Cited restaurant summaries** ([`genai/src/summary_job.py`](genai/src/summary_job.py))
- The model sees a restaurant's five most recent inspections and returns one to three claims (at most 90 words). Each claim cites the inspection, the violation where relevant, and an exact quote from the field it rests on: result code, violation text or inspector comment.
- A validator rejects any summary whose citations don't match the record: an unknown inspection or violation, a quote that isn't an exact substring of the named field, or a summary over the length limit. Meaning is left to the human reviewer.
- A person then approves or rejects each summary. For the 20 highest-risk restaurants: 18 passed the validator, 16 were approved. One rejection mentioned a failed inspection without saying it failed; the other added "unsafe temperature", which the record didn't say.
- The app shows only approved summaries, next to the latest inspection result.

**3. Themes as model features** ([`genai/src/theme_model_comparison.py`](genai/src/theme_model_comparison.py))
- 24 history features per inspection: for each of the 6 themes, how many past inspections in the last 90 and 365 days had it, whether the previous inspection had it, and days since it was last seen. Compared on the validation year with the same XGBoost settings and time split.
- PR AUC 0.4255 without themes and 0.4254 with them (paired bootstrap 95% interval for the difference: −0.005 to +0.005). **No measurable lift**, so the production model doesn't use them.

**Outputs in BigQuery** (dataset `genai`): `violation_theme_tags` (454 rows), `historical_theme_features` (one row per routine inspection) and `restaurant_summaries` (claims, citations and review status). A standard-library local explorer for browsing inspections and reviewing summaries offline is described in [`genai/LOCAL_EXPLORER.md`](genai/LOCAL_EXPLORER.md) (in Chinese).

## Repository layout

```
.
├── airflow/              Astronomer project: the 3 DAGs, Dockerfile, DAG tests
├── dbt/                  staging → intermediate → marts models, seeds, data tests
├── ml/                   EDA notebooks, feature SQL, training and scoring code, model card
├── genai/                theme tagging and evaluation set, cited summaries, BigQuery jobs, tests
├── app/                  Streamlit dashboard (one file per page in views/)
├── scripts/              copy ml/ and genai/ into airflow/include before a deploy; neighborhood seed builder
├── reports/figures/      pipeline, ERD and model evaluation figures
├── docs/                 data sources, data model, staging rules, GCP + Astronomer runbook,
│                         AI-usage log, dashboard screenshots
├── .github/workflows/    CI: ruff and dbt parse
├── .streamlit/           dashboard theme and a secrets template
└── .env.example          configuration template (no secrets in the repo)
```

## Running it

Every part reads from or writes to BigQuery, so you need a GCP project with the datasets above and local credentials (`gcloud auth application-default login`). Copy `.env.example` to `.env` and fill in your project. No data files or keys are stored in this repository; the raw data comes from [data.boston.gov](https://data.boston.gov/dataset/food-establishment-inspections).

| To do this | Start here |
|---|---|
| Set up GCS, BigQuery and Astronomer from scratch | [`docs/setup_gcp_astronomer.md`](docs/setup_gcp_astronomer.md) |
| Run or deploy the DAGs | [`airflow/README.md`](airflow/README.md) |
| Build the warehouse | [`dbt/README.md`](dbt/README.md) |
| Retrain or score the model | [`ml/MODEL_CARD.md`](ml/MODEL_CARD.md#retrain-and-score), [`ml/src/README.md`](ml/src/README.md) |
| Tag, evaluate, summarize | [`genai/README.md`](genai/README.md) |
| Run the dashboard | [`app/README.md`](app/README.md) |

Run the dashboard locally:

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r app/requirements.txt
streamlit run app/app.py          # from the repo root, http://localhost:8501
```

Tests:

```bash
python -m unittest discover -s genai/tests   # GenAI: standard library only
python -m pytest ml/tests airflow/tests      # ML and DAG tests (need the ML / Airflow environments)
ruff check .                                 # lint, as in CI
```

## Team

| Member | Role |
|---|---|
| Fei | Project lead and DevOps; 311 and license ingestion, dbt intermediate models and marts, the production build |
| Kai Tran | Data ingestion and warehouse: GCP and Astronomer setup, inspections ingestion, dbt staging layer, deployments |
| Bruce | Machine learning: EDA, target definition, features, model training and weekly scoring |
| Jesse Kinsmann | BI and app: the Streamlit dashboard |
| Irene (Yihui Tang) | Generative AI, Phases 1–2: raw data and variable review, the first tagging and summary pipeline and its BigQuery adapter |
| Yanlun | Generative AI, Phase 3 (took over from Irene); backup for machine learning |

**My part (Yanlun):**
- Theme tagging v2 and its evaluation: the taxonomy decisions and labeling rules, the override table, the frozen 200-item sample (which I labeled), the evaluation code and the error analysis.
- Restaurant summaries: the first batch for the 20 highest-risk restaurants and the human review of each one; fixed-list and keep-going options for the summary job.
- BigQuery integration: the `genai` dataset and its three tables, imported from the evaluated local run so the published tags are the ones that were scored.
- The `genai_weekly_refresh` DAG and its deployment to Astronomer, including fixes for how Astronomer runs DAG files from a bundle directory.
- The theme-feature comparison against the production risk model.
- Showing approved summaries and their citations in the dashboard's risk lookup.

The course required a log of AI-assistant use; it is in [`docs/ai_usage_log.md`](docs/ai_usage_log.md).
