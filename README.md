# ML Explainability Toolkit

Model interpretability techniques applied to real ML models — SHAP values, LIME explanations, and Partial Dependence Plots.

## Notebooks

| Notebook | Description |
|---|---|
| `shap-explanations.ipynb` | SHAP (SHapley Additive exPlanations) for global and local feature importance |
| `lime-explanations.ipynb` | LIME (Local Interpretable Model-agnostic Explanations) for individual predictions |
| `pdp-surrogate-models.ipynb` | Partial Dependence Plots and surrogate model explanations |

## Key Techniques

- **SHAP** — Shapley values for consistent feature attribution, summary plots, dependence plots, force plots
- **LIME** — Local surrogate models explaining individual predictions
- **PDP** — Partial Dependence Plots showing marginal feature effects
- **Surrogate Models** — Interpretable models approximating complex ones

## Tech Stack

- **Explainability:** shap, lime, sklearn.inspection
- **Models:** XGBoost, Random Forest, Gradient Boosting
- **Visualization:** SHAP plots, LIME explanations, PDP curves
