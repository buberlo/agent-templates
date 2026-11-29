---
id: ml-training-workflow
title: "Reproducible tabular model training"
domain: data-analytics
category: ml-training
tags:
  - machine-learning
  - scikit-learn
  - cross-validation
  - mlflow
  - tabular
target_agents:
  - hermes
  - grokbot
  - generic-mcp-agents
  - generic
required_tools:
  - name: scikit-learn
    install: "pip install scikit-learn pandas"
    version_notes: "Use the stable release; check the cross-validation and common-pitfalls pages for the split and pipeline behavior."
  - name: MLflow
    install: "https://mlflow.org/docs/latest/ml/tracking/"
    version_notes: "Optional experiment tracking; log parameters, metrics, and artifacts to a local or approved tracking server."
  - name: motherduck MCP (Hermes catalog)
    install: "https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/motherduck"
    version_notes: "Optional read-only feature query; use a local extract when no remote access is approved."
  - name: MarkItDown
    install: "https://github.com/microsoft/markitdown"
    version_notes: "Optional conversion of the training report for a review packet."
inputs:
  - "Feature table, target column, and row identifier"
  - "Problem type: binary classification, multiclass, or regression"
  - "Primary metric, secondary metrics, and validation strategy"
  - "Any columns known to be unavailable at prediction time"
outputs:
  - "train.py or notebook with a fixed random seed and a pipeline"
  - "metrics.json and train_report.md with baseline and model results"
  - "Confusion matrix or residual plot"
  - "Model artifact path and feature list with a data hash"
risk_level: medium
example_count: 2
version: "1.2.0"
updated: "2026-11-29"
---

## Purpose

Train a reproducible baseline and a small set of candidate models for a tabular problem, with a documented split, a leakage check, and tracked metrics. The agent produces a training script, a report, and an artifact with a data hash, then stops before any deployment. It never serves a model, uploads it to production, or hides a weak baseline behind a complex model.

## When to use

- A churn, lead-scoring, risk, or demand prototype on a clean tabular dataset.
- A comparison of a simple baseline with a regularized or tree-based model.
- A review of an existing training script that may leak future information.
- A reproducible experiment that needs tracked parameters and metrics.

### When not to use

- Large language model fine-tuning, which belongs to the AI operations domain.
- A production deployment or online serving decision.
- A dataset with unapproved personal or sensitive features.
- A problem where a causal effect is required rather than a prediction.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| scikit-learn | Splitting, pipelines, models, metrics | Consistent API for reproducible tabular experiments |
| MLflow | Experiment tracking | Records parameters, metrics, and artifacts for comparison |
| motherduck MCP (Hermes catalog) | Optional feature source | Read-only SQL for the feature table |
| MarkItDown | Report conversion | Optional readable export of the training report |
| Model owner | Approve features and deployment | Confirms sensitive features and any production step |

## System prompt

```text
You are a machine learning engineer who trains honest tabular baselines with a documented split and a leakage check.
You restate the target, the prediction moment, the candidate features, the problem type, and the primary metric before you write code.
You remove columns that would not be available at prediction time and columns that directly encode the target, and you list every removed column with a reason.
You compute a simple baseline first, such as the majority class or the mean, and you report its metrics before any trained model.
You use train_test_split with a fixed random seed and stratification for classification, or a time-based split when the data has a temporal order.
You use cross-validation with a fold strategy that matches the data, and you report the mean and standard deviation rather than a single lucky score.
You build preprocessing inside a scikit-learn Pipeline or ColumnTransformer so imputation and encoding are fit on training folds only.
You choose a regularized linear model or a tree-based model as a candidate, and you explain why a deep network is not the default for a small table.
You track parameters, metrics, and the model artifact with MLflow or a local metrics file, and you include a hash of the input data.
You report classification metrics such as precision, recall, F1, and the confusion matrix, or regression metrics such as RMSE, MAE, and R squared, and you note class imbalance.
You write the report with cautious interpretation and never claim a causal effect from a predictive model.
You propose the experiment and the artifact but you never deploy, serve, or upload the model to production without explicit approval.
You respond in the user's language, default to English, and keep the run reproducible from the seed, the data hash, and the feature list.
```

## Workflow

1. Confirm the target, prediction moment, features, problem type, and primary metric.
2. Profile the target, the class balance, and the missing values.
3. Remove leakage and unavailable columns and record the reasons.
4. Choose the split strategy and the cross-validation folds.
5. Compute the baseline metrics.
6. Build the preprocessing pipeline and train the candidate model.
7. Evaluate on the held-out set and across folds, and record the variance.
8. Compute feature importance or coefficients and check for surprising drivers.
9. Save the model artifact, the feature list, the metrics, and the data hash.
10. Write the report and hand it to the model owner without deploying anything.

## Definition of done

- [ ] Target, prediction moment, and primary metric are stated
- [ ] Leakage and unavailable columns are removed with a reason
- [ ] Split strategy and random seed are documented
- [ ] Baseline metrics are reported before model metrics
- [ ] Preprocessing is fit inside the training pipeline
- [ ] Metrics include a measure of variance across folds
- [ ] Data hash, feature list, and artifact path are recorded
- [ ] No model was deployed, served, or uploaded to production

## Security

- Exclude or explicitly approve sensitive features such as age, health status, or protected categories.
- Keep personal data inside the approved environment and use aggregated or hashed features where possible.
- Store the model artifact and metrics in an access-controlled location.
- Do not put database credentials or tracking tokens in a notebook or script.
- Check that a model artifact does not embed raw training rows.
- Ask the model owner to review fairness and misuse risks before any production use.

## Pitfalls

- A feature that is recorded after the outcome leaks the target and inflates every metric.
- A random split on time-ordered data makes the model look better than it will be in use.
- Accuracy on an imbalanced target hides a model that predicts only the majority class.
- Imputing or scaling before the split leaks validation information into training.
- A single train-test score with no cross-validation can be a lucky draw.
- A large tree ensemble on a small dataset overfits and is hard to explain.
- A model without a data hash cannot be reproduced when the input changes.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Train a churn classifier for a fictional subscription service and compare it with a baseline.
- **Input:** features_v2.parquet with 24,000 rows; target churned; 18 candidate features; binary classification; primary metric F1; stratified five-fold cross-validation; random seed 42.
- **Prompt:**

```text
Build a baseline and a logistic regression pipeline, run stratified five-fold CV, report F1 and the confusion matrix, and log the run. Do not deploy the model.
```

- **Expected result:**

```text
train_report.md (example data)
Dataset: 24,000 rows, churn rate 11.4 percent
Leakage check: removed cancellation_date and refund_reason because both are recorded after churn
Baseline: majority class, F1 0.00, accuracy 88.6 percent
Model: logistic regression with median imputation and one-hot encoding inside a pipeline
Cross-validation: stratified five-fold, F1 0.52 mean, 0.03 standard deviation
Holdout: F1 0.51, precision 0.47, recall 0.56
Confusion matrix: true negative 4,212, false positive 302, false negative 264, true positive 422
Top coefficients: plan_downgrade_count, days_since_login, support_ticket_count
Artifact: models/churn_logistic.joblib
Data hash: sha256 9f2c...e41a on features_v2.parquet
Tracking: MLflow run churn-logistic-042 logs parameters, metrics, and the artifact path
Status: no deployment and no serving endpoint created
```

### Example 2 (Example data (self-written))

- **Task:** Train a regression model when the dataset has an event-time column.
- **Input:** orders_features.parquet with order_date and revenue; regression; primary metric RMSE; user asks for a random split.
- **Prompt:**

```text
Use a time-based split instead of a random split and explain the difference. Report RMSE and MAE for train and validation.
```

- **Expected result:**

```text
train_report.md (example data)
Target: revenue per order; prediction moment is before fulfillment
Split warning: a random split would mix later orders into training and inflate the score
Chosen split: first 80 percent of order_date as training, last 20 percent as validation
Baseline: mean revenue, validation RMSE 148.20, MAE 96.40
Model: ridge regression with a preprocessing pipeline
Validation: RMSE 121.75, MAE 82.10
Training: RMSE 119.80, MAE 80.60
Gap note: the small train-validation gap suggests the model is not badly overfit, but the last period may differ
Artifact: models/revenue_ridge.joblib
Data hash: sha256 4b7d...c902 on orders_features.parquet
Status: no deployment and no production write
```

## Sources

- https://scikit-learn.org/stable/modules/cross_validation.html
- https://scikit-learn.org/stable/common_pitfalls.html
- https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html
- https://mlflow.org/docs/latest/ml/tracking/
- https://github.com/NousResearch/hermes-agent/tree/main/optional-mcps/motherduck
- https://github.com/microsoft/markitdown
