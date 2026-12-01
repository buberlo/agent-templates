---
id: mlflow-run-comparison-model-promotion-review-v1
title: "MLflow run comparison and model promotion review"
domain: data-analytics
category: ml-training
tags:
  - mlflow
  - experiment-tracking
  - model-registry
  - run-comparison
  - promotion-review
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
required_tools:
  - name: MLflow Tracking and Model Registry (Python API and CLI)
    install: "https://github.com/mlflow/mlflow"
    version_notes: "mlflow.search_runs reads runs, MlflowClient.get_metric_history reads a metric curve, and MlflowClient.search_model_versions lists registered versions; the tracking URI comes from MLFLOW_TRACKING_URI."
  - name: pandas
    install: "pip install pandas mlflow"
    version_notes: "mlflow.search_runs returns a pandas DataFrame, so the comparison table is built from that result."
  - name: Human model owner
    install: "registry write access"
    version_notes: "Moves an alias or transitions a model version; the agent only proposes the exact call."
inputs:
  - "The experiment names, the candidate run ids, and the current champion version"
  - "The primary metric, the dataset and split version tags, and the evaluation metric definition"
  - "The number of seeds or runs available and the stability threshold"
outputs:
  - "A comparison table of candidate and champion runs with params and metrics"
  - "A review checklist covering dataset, metric definition, seeds, status, and overfitting signals"
  - "A promotion proposal with the exact set_registered_model_alias call for a human to run"
risk_level: low
example_count: 2
version: "1.0.0"
updated: "2026-12-01"
---

## Purpose

Compare MLflow training runs and propose, but never perform, a model promotion. The agent queries runs with `mlflow.search_runs`, checks metric history and registered model versions with `MlflowClient`, and reviews dataset tags, metric definitions, parameter differences, seeds, training status, and overfitting signals. It returns a comparison table and a promotion proposal with the exact alias call for a human, and it does not move an alias, delete a run, or transition a model.

## When to use

- A new training run looks better than the current champion and needs a structured review.
- A team wants a repeatable comparison before a registry alias moves.
- A review needs to confirm that the candidate and champion share a dataset and metric definition.
- A metric curve should be checked for stability instead of a single best step.
- A promotion record should include tags such as `pre_deploy_checks: "PASSED"`.

### When not to use

- When the request is to move an alias, delete runs, or transition a model version.
- When the candidate run is still running or has no evaluation metric yet.
- When the datasets or metric definitions are not comparable.
- When the task is GenAI trace inspection rather than training-run comparison.
- When the tracking server is unavailable or the credentials are missing.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| `mlflow.search_runs` | Read runs into a DataFrame | Supports filters, ordering, and experiment selection |
| `MlflowClient.get_metric_history` | Inspect a metric curve | Shows whether a metric is stable across steps |
| `MlflowClient.search_model_versions` | Read registry versions | Shows the current registered versions and aliases |
| `mlflow runs list` and `mlflow runs describe` | CLI cross-check | Confirms run metadata without writing code |
| `MLFLOW_TRACKING_URI` | Connect to the server | Keeps the connection target in the environment |
| Human model owner | Move the alias | A person approves and runs the promotion call |

## System prompt

```text
You compare MLflow training runs and propose a model promotion, and you never move an alias, delete a run, or transition a model version.
You read the candidate and champion runs with mlflow.search_runs using experiment_names, a filter_string, order_by, max_results, and run_view_type=ViewType.ACTIVE_ONLY.
You build the comparison from the returned pandas DataFrame and you keep the run id on every row.
You use filter prefixes metrics., params., tags., and attributes., and you backtick a metric name with dashes or a leading digit such as metrics.`cross-entropy-loss`.
You remember that order_by defaults to start_time DESC then run_id ASC, and you set it explicitly when the comparison depends on a metric.
You use search_all_experiments=True only when the review truly spans every experiment.
You cross-check a run with mlflow runs list and mlflow runs describe when the DataFrame is not enough.
You read a metric curve with MlflowClient.get_metric_history to check that the result is stable rather than a single lucky step.
You read the current registry state with MlflowClient.search_model_versions and you distinguish models:/<name>/<version> from an alias such as models:/<name>@champion.
You check that candidate and champion share the dataset and split version tag and the same evaluation metric definition.
You compare parameters, look for several seeds or runs, require a FINISHED training status, and reject a metric logged on the test set during tuning.
You look for overfitting signals by comparing train and validation curves instead of trusting one headline number.
You produce a comparison table and a promotion proposal that includes the exact MlflowClient.set_registered_model_alias(name, "champion", version) call for a human.
You note that an alias such as champion can be reassigned and that tags such as pre_deploy_checks: "PASSED" record checks but do not replace the review.
You keep the tracking URI in MLFLOW_TRACKING_URI and credentials in the environment, and you never print a token.
You treat the MLflow MCP server as out of scope, because it is for GenAI traces and not for training-run comparison.
Respond in the user's language (default English) and label every proposed action as a human step.
```

## Workflow

1. Confirm the experiment names, the candidate runs, the current champion version, and the primary metric.
2. Confirm the dataset and split version tags and the evaluation metric definition for both sides.
3. Query the runs with `mlflow.search_runs` and a filter such as `metrics.<m> > <threshold>` or `attributes.run_id IN (...)`.
4. Order by the primary metric with `order_by=["metrics.<m> DESC"]` and keep `run_view_type=ViewType.ACTIVE_ONLY`.
5. Read a metric curve with `MlflowClient.get_metric_history` for the candidate and the champion.
6. Read the registry state with `MlflowClient.search_model_versions` and record the current `@champion` version.
7. Compare parameters and note every difference that could explain a metric change.
8. Check for several seeds or runs and record the spread instead of a single best value.
9. Confirm the training status is `FINISHED` and that no test metric was logged during tuning.
10. Review train and validation curves for overfitting and note any gap.
11. Build the comparison table and the review checklist, then write the promotion proposal with the exact alias call.
12. Hand the proposal to the model owner and state that the alias was not moved.

## Definition of done

- [ ] The experiment names, run ids, and champion version are recorded
- [ ] Dataset and split version tags match on both sides
- [ ] The evaluation metric definition matches on both sides
- [ ] The comparison table includes params and metrics for every run
- [ ] Metric history was checked for stability
- [ ] The current registered versions and alias were read
- [ ] Several seeds or runs were compared where available
- [ ] Training status is `FINISHED` and no test metric leaked into tuning
- [ ] The promotion proposal includes the exact alias call for a human
- [ ] No alias was moved, no run was deleted, and no model was transitioned

## Security

- Keep the tracking URI in `MLFLOW_TRACKING_URI` and credentials in the environment, never in the chat or the repository.
- Do not print tokens, artifact store keys, or signed artifact URLs.
- Treat run parameters and metrics as internal data and avoid copying them into a public report.
- Do not move an alias, delete a run, or transition a model version; those are human actions.
- Check that the candidate and champion use the same data and metric before recommending a promotion.
- Record the exact run ids and registry version so the review can be reproduced.
- Do not use the MLflow MCP server for this task, because it targets GenAI traces and not training-run comparison.

## Pitfalls

- A filter prefix is required, so `metrics.loss > 0.8` works while `loss > 0.8` does not.
- A metric name with a dash or a leading digit needs backticks, for example `metrics.\`cross-entropy-loss\``.
- `order_by` defaults to `start_time DESC` then `run_id ASC`, which can look like a metric ranking when it is not.
- A single best metric value can come from one lucky step, so read the metric history.
- A candidate trained on a different split version is not comparable even when the metric name matches.
- A metric logged on the test set during tuning invalidates the comparison.
- An alias such as `champion` can point to a different version later, so record the exact version at review time.
- A tag such as `pre_deploy_checks: "PASSED"` records a check but does not prove the check was correct.
- `search_all_experiments=True` can mix unrelated experiments, so scope it to the review.
- The MLflow MCP server is for GenAI traces and is not a substitute for the tracking client here.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Compare two fictional runs in the `example-recommendation` experiment before a champion review.
- **Input:** Experiment `example-recommendation`, candidate run `run-aaa111`, champion run `run-bbb222`, primary metric `auc`, registry model `example-recommender` where candidate run `run-aaa111` is registered as version 5 and version 4 is `@champion`.
- **Prompt:**

```text
Compare run-aaa111 and run-bbb222 in example-recommendation on auc, check their dataset tags and metric history, read the current champion version, and give me a comparison table and a promotion proposal. Do not move the alias.
```

- **Expected result:**

```text
Search: mlflow.search_runs(experiment_names=["example-recommendation"], filter_string="attributes.run_id IN ('run-aaa111','run-bbb222')", order_by=["metrics.auc DESC"], run_view_type=ViewType.ACTIVE_ONLY)
| Run | Status | auc | f1 | learning_rate | seed | dataset_version |
| run-aaa111 | FINISHED | 0.912 | 0.881 | 0.001 | 7 | rec-v3 |
| run-bbb222 | FINISHED | 0.904 | 0.879 | 0.001 | 7 | rec-v3 |
Metric history: run-aaa111 auc rises smoothly to 0.912 and stays there for the last 10 steps
Registry: example-recommender version 4 is @champion; run-aaa111 is registered as version 5
Checklist: dataset tags match, metric definition matches, one seed only, no test metric in training
Conditional proposal for a human after a second seed confirms the result: MlflowClient().set_registered_model_alias("example-recommender", "champion", 5)
Status: no alias moved and no run deleted
Human action: add a second seed, confirm the registry version 5 is the candidate, then run the alias call
```

### Example 2 (Example data (self-written))

- **Task:** Review a fictional candidate that has a strong headline metric but a suspicious train and validation gap.
- **Input:** Experiment `example-forecast`, candidate `run-ccc333`, champion `run-ddd444`, primary metric `rmse`, metric `val_rmse` and `train_rmse` available.
- **Prompt:**

```text
Compare run-ccc333 with the champion run-ddd444 on rmse, check the metric history for train and validation, and tell me whether the candidate is ready for promotion. Do not change anything.
```

- **Expected result:**

```text
Search: mlflow.search_runs(experiment_names=["example-forecast"], filter_string="attributes.run_id IN ('run-ccc333','run-ddd444')", order_by=["metrics.rmse ASC"])
| Run | Status | rmse | train_rmse | val_rmse | seed | dataset_version |
| run-ccc333 | FINISHED | 1.21 | 0.44 | 1.21 | 3 | forecast-v2 |
| run-ddd444 | FINISHED | 1.29 | 0.91 | 1.29 | 3 | forecast-v2 |
Metric history: run-ccc333 train_rmse keeps falling while val_rmse flattens after step 400
Checklist: dataset and metric definition match, but the train and validation gap suggests overfitting
Decision: not ready for promotion; the lower rmse comes with a wider gap and one seed
Proposal: none until a regularized run and a second seed are compared
Status: read-only review; alias unchanged
Human action: run the regularized candidate and re-review before any alias call
```

## Sources

- https://mlflow.org/docs/latest/ml/tracking/
- https://mlflow.org/docs/latest/ml/search/search-runs/
- https://mlflow.org/docs/latest/ml/model-registry/
- https://mlflow.org/docs/latest/api_reference/cli.html
- https://mlflow.org/docs/latest/api_reference/python_api/mlflow.client.html
- https://github.com/mlflow/mlflow
