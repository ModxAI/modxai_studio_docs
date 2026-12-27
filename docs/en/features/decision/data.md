# Preparing Decision Data

> v1.2.2
> 2026-12

Prepare datasets for Decision Fine-Tuning under **Self-Improvement → Data → TRN → Text**. You can either import pre-labeled JSON / JSONL records directly or synthesize structured labels in batch from raw documents, tickets, or articles using AI against your **Decision Rules**.

## Two Data Preparation Paths

| Source Data | UI Selection | Pipeline Behavior |
| --- | --- | --- |
| Pre-labeled JSON / JSONL records | Set File Type to **JSON** and Training Format to **Decision Data** | Validates schema and splits output directly (runs Steps 0 and 10 only), bypassing text cleaning and AI synthesis |
| Unlabeled raw documents or records | Select **Decision Labeling** in Step 4 (AI Synthesis) and set Export Format to **Decision Data** (both options must be paired) | Splits and cleans text (requires at least 3 independent segments / valid deduplicated clusters for leak-free 3-way splitting), synthesizes structured labels in batch against your rules, and splits output sets |

Note: When synthesizing labels from raw documents, **Decision Labeling** and **Decision Data** must be selected together; enabling only one prevents the job from starting.

## Configuring Decision Rules

Before running batch label synthesis, define your questions and judgment criteria. Click **Configure Rules** on the page to open the rule drawer, which supports three authoring modes (when importing pre-labeled JSON / JSONL records, rules can be omitted and inferred automatically from your dataset):

### Option 1: Natural-Language Smart Generate (Recommended)

1. Switch to the **Smart Generate** tab and choose a local or online model for rule drafting.
2. Describe your domain scenario and judgment rubric in plain language (for example: *"Determine whether an industry article relates to energy-storage projects and rate its priority from 1 to 5"*), then click **Smart Generate**.
3. Review the generated questions in **Rule Preview** below. You can refine rule names, question prompts, and option descriptions directly, or click **Add Question**, **Add Option**, and **Add Level**.

### Option 2: Import an Existing Rule File

Click **Import File** to load a local JSON schema file, then inspect or adjust fields in **Rule Preview**.

### Option 3: Manual Question Authoring

In **Rule Preview**, click **Add Question**, choose **Yes/No**, **Single Choice**, or **Score**, and fill in prompts and option criteria manually.

### Validate and Apply

When finished editing, click **Validate Rules** first (if a Single Choice question lacks a fallback option, ModxAI automatically appends a `none` option and notifies you). Once status shows **Validation Passed**, click **Apply Rules**. If a data-processing job is already running, updated rules take effect on the next run.

## Automatic Train, Eval, and Test Splitting

During the output stage, ModxAI automatically partitions the processed dataset into three isolated files under `final/` in your output directory (exact paths are recorded in `training_dataset_manifest.json`):

- **Training Set (`train`)**: Used during **Decision Fine-Tuning** to update model weights.
- **Validation Set (`eval`)**: Monitors validation loss during training and performs automatic confidence calibration at completion.
- **Test Set (`test`)**: Held-out dataset reserved exclusively for [Decision Evaluation](./evaluation.md)—never mix it into training.

To prevent near-duplicate records from leaking across `train` and `test` and inflating accuracy metrics, ModxAI groups content-similar items together before splitting so near-duplicates stay within the same subset. Keep two guidelines in mind when preparing source material:

- **Ensure Sufficient Volume and Topic Diversity**: All three splits require valid records, and nearly identical inputs across the entire corpus will trigger an insufficient-diversity warning at export.
- **Keep Individual Inputs Concise**: Decision samples default to a `2048`-token maximum sequence length; segment long documents or extract summaries before labeling.

## Practical Notes

- Logs produced by **Uncertain Records** during live inference contain anonymized low-confidence inputs without ground-truth answers and cannot be fed directly into data processing or fine-tuning. Review recurring uncertain patterns, label a targeted batch with ground-truth answers, and import them as new training data.
- Preserve your held-out `test` split intact across retraining iterations so every model version is benchmarked against a consistent baseline.

Next: [Training & Export](./training.md)
