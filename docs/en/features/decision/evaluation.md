# Decision Evaluation & Release Gate

> v1.2.2
> 2026-12

After exporting a decision model, run an evaluation pass against your held-out `test` split to verify judgment accuracy, confidence calibration error, and single-request latency before deploying the model into production workflows.

Open **Self-Improvement → Training → Evaluate** and switch the evaluation mode at the top of the page from **General Benchmarks** to **Decision Evaluation**.

## Running an Evaluation

1. Under **Evaluation Setup**, select the target **Decision Model**.
2. Under **Test Set**, select your labeled JSONL test file (the `test` split produced during data preparation).
3. Configure optional evaluation controls as needed:
   - **Task Filter**: Leave empty to evaluate all tasks in the schema, or select a specific task key.
   - **Baseline Comparison**: Pick a prior evaluation record to compute metric deltas automatically upon completion.
   - **Release Gate**: Enable and click **Gate Thresholds** to set deployment pass criteria (such as minimum accuracy, maximum calibration error, or maximum latency).
4. Click **Start Evaluation**. Completed runs remain accessible in **Evaluation History** on the right.

## Understanding Evaluation Metrics

### Summary Metrics

| UI Metric | Meaning | Direction |
| --- | --- | --- |
| **Overall Accuracy** | Mean accuracy across all samples and all questions | Higher is better |
| **Exact Match** | Share of samples where every question on the record was answered correctly | Higher is better (important for multi-question schemas) |
| **Macro Score** | Unweighted mean score giving equal weight to every class | Higher is better (more informative than raw accuracy on imbalanced classes) |
| **Calibration Error** | Gap between predicted confidence scores and observed accuracy | **Lower is better** (indicates trustworthy high-confidence predictions) |
| **Median Latency / P95 Latency** | 50th-percentile and 95th-percentile per-judgment response time | Lower is better |

Below the summary cards, per-question accuracy and error counts are itemized individually; **Yes/No** questions additionally report **Precision**, **Recall**, and **False Positive Rate**.

### Inspecting Error Cases and Comparing Baselines

- **Inspect & Export Error Cases**: Click **View Error Cases** to open the inspection drawer, filter by question or toggle **Errors Only**, compare ground-truth labels against predicted values and confidence scores row by row, and click **Export Errors** or **Export Report** for offline analysis.
- **Baseline Comparison**: When a **Baseline Comparison** record is selected, ModxAI computes metric deltas only when both runs share the **exact same test dataset, decision schema, and sample scope**; if the test file or rules changed, the UI marks the pair as **Not Comparable** to prevent misleading comparisons.

## Automated Quality Gating with Release Gate

Inside **Gate Thresholds**, set thresholds for **Min Accuracy**, **Min Macro Score**, **Max Error**, or **Max Latency**. When evaluation finishes, the run is badged **Gate Passed** or **Gate Failed** (manually aborted runs, modified model files, or sample execution errors are marked as failed automatically).

Release Gates pair naturally with [Scheduled Tasks](../scheduler/overview.md): chaining a **Decision Evaluation** task downstream of retraining ensures only models meeting every threshold succeed, automatically blocking downstream tasks if any gate fails. You can also trigger evaluations programmatically via Agent tools or `modx service invoke decision.evaluate`.

Next: [Loading & Invocation](./usage.md)
