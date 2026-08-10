[README.md](https://github.com/user-attachments/files/30891360/README.md)
# MSIN0114-Dissertation Candidate-SKZB5# 

Predicting Underheating Risk in UK Social Housing

This repository contains the full analysis pipeline for a dissertation project that builds
property-level metrics from smart-heating telemetry and daily aggregate data, extends those
metrics across an entire social housing portfolio, and uses them to predict **underheating
risk** (the share of days a property's internal temperature stays below 18 °C) **in-season**,
re-scoring every property as a winter progresses.

Every notebook is self-documenting: each is organised into numbered sections with markdown
commentary that explains *what* each step does, *why* it's done that way, and what the
resulting numbers mean. This README is a map of how the notebooks fit together, not a
replacement for reading them.

## Research pipeline

The project runs in three stages, each in its own `notebooks/` subfolder. Later stages consume
the CSV/JSON outputs of earlier ones (all written to `outputs/`), so the notebooks are meant to
be read/run in numeric order within and across folders.

### 1. Metrics: metrics from telemetry

Telemetry (10-minute resolution internal/external temperature and heating state) is available
for only ~100 properties. From it, three physically-grounded metrics are derived per property:

| Metric | Notebook(s) | Idea |
|---|---|---|
| **Heat decay rate (k)** | `1.1` EDA, `1.2` pipeline, `1.3` validation | Newton's-law-of-cooling exponential decay fitted to overnight, heating-off windows |
| **Heating rate** | `1.1` EDA, `1.4` pipeline, `1.5` validation | Linear warm-up rate (°C/hr) fitted to heating-on windows |
| **Heating use** | `1.6` EDA, `1.7` pipeline | Mean daily heating hours on cold, occupied days, from the daily-aggregate dataset (7,984 properties) |

### 2. Approximations of Metrics — extending k and heating rate portfolio-wide

Telemetry only covers ~100 properties, but daily aggregate data covers the full portfolio
(7,984 properties). This stage (`2.1` EDA, `2.2` pipeline, `2.3` validation) derives
finite-difference approximations of heat decay and heating rate from the daily aggregates,
validates them against the telemetry ground truth on the overlap sample (Spearman ≈ 0.81 for
k, ≈ 0.87 for heating rate), and calibrates them onto the telemetry scale via a linear fit so
that telemetry-derived values can later be swapped in without retraining.

### 3. Modelling In-Season Underheating Risk

Builds a model that re-scores every property at five 4-weekly checkpoints through the winter
(4/8/12/16/20 weeks), predicting the *remaining* season's underheating rate from the season
observed *so far*.

- `3.1`  dataset assembly (one dataset per checkpoint, strict observation/remaining-season split)
- `3.2` EDA (target shape, missingness, collinearity, train/test shift)
- `3.3` model comparison: two baselines (persistence, raw extrapolation) vs. fractional
  logit, ZOIB, and XGBoost, with bootstrap and seed-sensitivity checks. XGBoost wins on MAE at
  every checkpoint.
- `3.4` the winning model's deployment: calibration and coverage checks, a second
  "actionable-only" SHAP model so landlords get drivers they can act on rather than
  a restatement of past underheating, risk bands, and the dashboard output table

## Repository layout

```
notebooks/
  1 Metrics/                                Telemetry-derived heat decay, heating rate, heating use
  2 Approximations of Metrics/              Portfolio-wide approximations of the above, calibrated to telemetry
  3 Modelling In-Season Underheating Risk/  4-weekly-checkpoint scoring model + SHAP attribution
data/
  telemetry/{raw,processed}/              ~100-property, 10-minute-resolution telemetry
  daily_aggregates/{raw,processed}/       Portfolio-wide daily aggregates + EPC/fabric characteristics
outputs/                                  Every CSV/JSON/PNG/HTML produced by the notebooks
src/, tests/                              Scaffolding reserved for future extraction of shared code (currently unused — all logic lives in the notebooks)
requirements.txt                          Full pip freeze of the project's virtual environment
```

Property identifiers throughout (`property_id_obf`) are obfuscated in the source data.

## Setup

The project targets Python 3.11 (developed against 3.11.9).

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install -r requirements.txt
```

`requirements.txt` is a full `pip freeze` of the working environment (Jupyter/JupyterLab,
pandas, scikit-learn, xgboost, shap, statsmodels, matplotlib/seaborn, boto3, etc.), so
`pip install -r requirements.txt` reproduces it exactly.

Launch notebooks with:

```bash
jupyter lab
```

An `.env` file is present for local configuration (e.g. credentials for `boto3`-based data
pulls) but is not required to re-run the analysis against the CSVs already checked into
`data/`.

## Reproducing the analysis

Each notebook reads its inputs with absolute paths (rooted at this repository) and writes its
outputs to `outputs/`, so notebooks can be re-run individually. Because later stages depend on
earlier stages' outputs, a full from-scratch reproduction should follow numeric order:
`1.1 → 1.2 → … → 1.7 → 2.1 → 2.2 → 2.3 → 3.1 → … → 3.4`.

All hyperparameter search and train/test splitting is seeded (`SEED = 42`) and every
transformation fitted on data (imputation medians, calibration coefficients, category
schemas) is fit on the training winter only, so re-running end to end reproduces the reported
numbers exactly.
