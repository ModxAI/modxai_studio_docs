# Loading & Invocation

> v1.2.2
> 2026-12

Once a decision model has been exported and verified against your test set, load it in Model Center and connect it to Agent tools, Recursive Self-Improvement (RSI), Scheduled Tasks, ModxAI CLI, or local HTTP endpoints. Decision models run on an independent slot alongside chat models so both can remain loaded simultaneously without resource contention.

## Importing and Loading in Model Center

1. Open **Model Center** from the left navigation bar and switch to the **Decision Models** tab.
2. Models exported with **Auto-register** enabled appear automatically; otherwise click **Import** and select your exported `.gguf` file. When `decision_schema.json` resides in the same folder, ModxAI links the schema automatically.
3. Select the model, click **Load**, and confirm.

Click the action column on any decision model row to open **Decision Settings** (reload the model after changing runtime settings):

| Setting | Description |
| --- | --- |
| **Context Size** | Maximum input token length per judgment (`4096` by default; cannot be set to `0`) |
| **Compute Device** | **Auto** by default, or manually select a target hardware device |
| **Memory Lock** | Pins model weights in physical RAM to reduce paging latency spikes |
| **Uncertain Records** | Logs anonymized low-confidence inputs during live runs to surface rule or data blind spots |
| **Rule Preview** | Displays the tasks, question types, and option criteria bound to this model |

### Using Uncertain Records for Iterative Improvement

When **Uncertain Records** is enabled, any live judgment where at least one question returns a confidence score below **0.65** appends an anonymized input entry to a local rotating log (rotates automatically at 50 MiB; logging pauses automatically during **Decision Evaluation** and RSI Objective Judge runs so test items never pollute operational logs).

Note that **uncertain logs record low-confidence raw inputs only, without ground-truth answers**, so they cannot be used directly as fine-tuning or evaluation files. Instead, pair them with a **Uncertain Threshold Check** scheduled task to monitor volume; when a recurring pattern accumulates, label a targeted batch with ground-truth answers and retrain.

## Five Invocation Channels

### 1. Agent Decision Acceleration (4 Built-In Slots, Recommended)

Without writing code or asking the primary model to assemble tool arguments manually, you can open **Runtime Settings → Decision Acceleration** in the desktop Agent Workbench (or `/agent` → **Decision Acceleration** in the CLI TUI), pick a registered local decision model for each of the four built-in slots, and click **Apply Rules** in the **Pass Rules** drawer (when different slots use different decision models, ModxAI switches them automatically on demand):

| Acceleration Slot | Purpose | Recommended Configuration |
| --- | --- | --- |
| **Web Filtering** | Automatically filters low-relevance web search results and soft-folds unrelated fetched body text before passing context to the primary role | Enable **Pass on Uncertain** if needed so borderline references are not dropped |
| **File Filtering** | Uses a decision model to batch-screen relevant workspace files before the primary role reads them in full | Ideal for medium-to-large codebases or document repositories |
| **Reply Evaluation** | Evaluates the primary role's final response against objective criteria before delivery and sends failing drafts back for revision | Confirm and apply rules before enabling; turning off **Pass on Uncertain** is recommended; applies to the primary role only |
| **Safety Review** | Screens high-risk user inputs and external tool outputs upfront at roughly 0.1-second latency | Confirm and apply rules before enabling; turning off **Pass on Uncertain** is recommended; delegated sub-roles inherit this setting automatically |

### 2. Agent Tools

1. In the Agent Workbench, click the wrench icon in the header to open tool selection for your main role or delegated sub-role.
2. Expand the **Decision Models** category and enable the tools needed for the role:
   - **Find Decision Models**: Inspect registered decision models, load status, and bound rule summaries.
   - **Run Decision Judgment**: Evaluate plain text or structured JSON against rules (auto-loads the model on demand if unloaded), returning structured answers and confidence scores.
   - **Start Decision Evaluation**: Launch a test-set evaluation and release-gate check.
   - **Get Evaluation Results**: Inspect evaluation progress, metrics, gate status, and error summaries.
3. Describe the target items and rule task directly in chat, for example:

> *"Use the decision model with the `article_screening` task to evaluate relevance and priority across the drafts in this workspace, then summarize high-priority items."*

See [Use Studio Features from an Agent](../agent/app-services.md).

### 3. RSI Objective Judge

When creating a task under **Self-Improvement**, expand **Objective Judge** to pair a rule-bound decision model alongside the teacher LLM:

- Configure **Evaluation Task** and **Input Scope** (**Student Answer Only** or **Tool Evidence & Answer**), and adjust **Teacher** vs. **Objective** weighting via the linked **Judge Weights** slider (fixed to a combined `100%`).
- Under **Scoring Rules**, click **Add Rule** to define **Rule Question**, **Expected Answer**, and **Rule Weight**, and optionally enable **Veto** with a **Score Cap** for non-negotiable criteria. Whenever a veto rule triggers, that round is marked **Veto Triggered — Round Not Adopted**, its blended score cannot exceed the score cap, and it cannot trigger early target-score stopping.

See [Configure and Start a Run](../rsi/configure.md) and [Compare and Export Results](../rsi/results.md).

### 4. Scheduled Decision Evaluation

Under **More → Scheduled Tasks**, create a **Decision Evaluation** task in one of two modes:

- **Frozen-Set Evaluation**: Runs on a schedule or triggers automatically downstream of a training task to validate newly trained models against a fixed test set; failing the release gate marks the task failed and blocks downstream dependent tasks.
- **Uncertain Threshold Check**: Periodically checks whether accumulated low-confidence entries exceed a configured threshold and sends a notification when new labeled samples are warranted.

See [Scheduled Tasks Overview](../scheduler/overview.md).

### 5. ModxAI CLI and Local HTTP API

Automation scripts and external agents can invoke decision models directly via ModxAI CLI or the local HTTP endpoint.

**Via ModxAI CLI:**

```bash
# 1. Register and load a decision model (runs independently alongside chat models)
modx model register /path/to/decision-model-Q8_0.gguf \
  --category decision --schema /path/to/decision_schema.json
modx model load decision-model-Q8_0 --backend decision --context-size 4096 --ttl 1200

# 2. Inspect parameters and run a structured judgment
modx service describe decision.infer
modx service invoke decision.infer --params-json '{
  "state": "Text or JSON payload to evaluate",
  "task_key": "your_task_key"
}'

# 3. Launch a test-set evaluation and inspect results
modx service invoke decision.evaluate --params-json '{
  "model_id": "<model_id>",
  "dataset_path": "/path/to/test.jsonl",
  "gate_thresholds": {"min_overall_accuracy": 0.85, "max_mean_ece": 0.15}
}'
modx service invoke decision.evaluate_get --params-json '{"eval_id": "<eval_id>"}'
```

**Via Local HTTP API:**

Once a decision model is loaded, external programs can send requests to `POST /v1/systemone` (this endpoint requires the model to be loaded beforehand, and decision models are omitted from the `/v1/models` chat model list):

- `state` (required): Plain text, JSON object, or JSON array to evaluate (text and JSON only; images, audio, video, and files are not supported).
- `model` (optional): Name or ID of a loaded decision model.
- `task_key` (optional): Specific task key within the model's bound schema.
- `questions` (optional): Ad-hoc question definitions; defaults to the model's bound schema when omitted.
- `timeout` (optional): Request timeout in seconds (`60` by default).
