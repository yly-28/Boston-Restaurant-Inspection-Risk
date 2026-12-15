# Report figures

Figures used in the Phase 1 and Phase 2 presentations.

| Figure | Shows |
|---|---|
| [`phase1_fig1_pipeline.png`](figures/phase1_fig1_pipeline.png) | The Phase 1 pipeline: CKAN API → Airflow → GCS → BigQuery raw → dbt staging and intermediate |
| [`phase1_fig2_eda.png`](figures/phase1_fig2_eda.png) | First look at the inspection data |
| [`phase1_fig_erd.png`](figures/phase1_fig_erd.png) | How the warehouse tables join (see also [`docs/data_model.md`](../docs/data_model.md)) |
| [`phase2_fig1_gains.png`](figures/phase2_fig1_gains.png) | Cumulative gains on the test year: model vs the best rule vs random order |
| [`phase2_fig2_calibration.png`](figures/phase2_fig2_calibration.png) | Calibration: predicted vs observed critical-violation rate |
| [`phase2_fig3_importance.png`](figures/phase2_fig3_importance.png) | Permutation importance of the top features |
| [`phase2_fig4_model_comparison.png`](figures/phase2_fig4_model_comparison.png) | Rules, logistic regression, gradient boosting and XGBoost compared |
| [`phase2_fig5_experiments.png`](figures/phase2_fig5_experiments.png) | Training-window and feature-group experiments |

The Phase 2 figures are produced by [`ml/src/train.py`](../ml/src/train.py); details in the [model card](../ml/MODEL_CARD.md).
