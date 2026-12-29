# Telecom Churn Prediction — Keeping Customers Before the One-Year Renewal Cliff

Predicting telecom customer churn and turning the model into a
retention proposal, developed for the GCI World 2026 Final Assignment.

## Key finding

Churn spikes sharply at the one-year mark: customers at **11–12 months
of tenure churn at 63.7%** — the "renewal cliff". Retention effort
should therefore land *before* month 11, not after customers leave.

## Model

- **HistGradientBoostingClassifier** (scikit-learn)
- **ROC-AUC 0.692** on held-out data
- Features include tenure, equipment age, usage change, and handset
  price; exploratory analysis of churn by each factor is in the
  notebook.

## Repository contents

- `notebooks/telecom-churn-prediction.ipynb` — data exploration,
  feature engineering, model training and evaluation.
- `slides/telecom-churn-proposal.pdf` — business proposal slides:
  the renewal-cliff finding, target segments, and retention actions.

## Notes

- Course assignment project; dataset is not redistributed here.
- Built with Python, pandas, and scikit-learn.
