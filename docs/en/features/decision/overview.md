# Decision Models Overview

> v1.2.2
> 2026-12

Everyday workflows often involve high-frequency, rule-defined judgments—such as screening document relevance, routing tickets, assigning tags, checking policy compliance, or scoring items against fixed rubrics. Invoking a full generative chat LLM for every judgment adds latency and ties up your primary model slot.

A **Decision Model** is a lightweight local model dedicated to structured judgment. Rather than generating free-form conversational prose, it evaluates plain-text or JSON inputs against predefined rules and returns structured answers with calibrated confidence scores in roughly 0.1 seconds.

In ModxAI, decision models run on an independent slot alongside chat and vision models—both can remain resident in memory simultaneously without competing for the chat inference slot. A common pattern pairs the two: the decision model handles high-frequency pre-filtering, classification, or objective rubric scoring while your chat model focuses on complex reasoning and synthesis.

## When to Use Decision Models

| Scenario | Fit | Notes |
| --- | --- | --- |
| Content pre-screening, ticket routing, tag classification | Recommended | Fixed choices, clear rules, low latency, deterministic schema |
| Compliance checks, safety gating, quality thresholds | Recommended | Returns structured verdicts with confidence scores for automated branching |
| Agent **Decision Acceleration** (Web Filtering / File Filtering / Reply Evaluation / Safety Review) | Recommended | Accelerates retrieval, file screening, reply checks, and safety gating upfront to reduce wasted context on the primary model |
| Objective scoring in Recursive Self-Improvement (RSI) | Recommended | Evaluates explicit rules independently, reducing generative self-grading bias |
| Open-ended Q&A, long-form writing, code generation | Not suitable | Decision models output structured answers only, not free-form text |
| Image, audio, video, or binary attachment judgment | Not suitable | Accepts plain text and JSON inputs only |

## Three Supported Question Types

A single **Decision Schema** can define one or multiple questions, returning judgments for every question in a single inference pass:

| Question Type | UI Label | Definition | Output |
| --- | --- | --- | --- |
| Binary judgment | **Yes/No** | Question prompt plus optional criteria for **Yes** (`Yes`) and **No** (`No`) | `Yes` / `No` (displayed as Yes / No in the UI), confidence score, and class probabilities |
| Multi-class choice | **Single Choice** | Two or more options with per-option descriptions | Selected option key, confidence score, and per-option probabilities |
| Graded rubric | **Score** | 2 to 10 ordered score levels from lowest to highest | Composite numeric score, best-matching level, and confidence score |

## End-to-End Lifecycle

1. **Prepare Data & Rules** (**Self-Improvement → Data**): Import pre-labeled JSON/JSONL records, or batch-synthesize labels from raw documents against your **Decision Rules**, automatically splitting into `train`, `eval`, and `test` sets.
2. **Fine-Tune** (**Self-Improvement → Training → Prepare / Monitor**): Select **Decision Fine-Tuning** on a local Hugging Face `Qwen3.5` base model, with automatic confidence calibration at the end of training.
3. **Merge & Export** (**Self-Improvement → Training → Quantize**): Merge weights into a standalone GGUF model and optionally enable **Auto-register** to add it directly to Model Center.
4. **Evaluate & Gate** (**Self-Improvement → Training → Evaluate → Decision Evaluation**): Verify accuracy, calibration error, and latency on the held-out `test` set against release gate thresholds before deployment.
5. **Load & Invoke** (**Model Center → Decision Models**): Load the model and connect it to Agent tools, RSI Objective Judge, Scheduled Tasks, or CLI / HTTP endpoints.

## Four Ways to Invoke

Because decision models do not generate conversational replies, they cannot be selected directly as a main or sub-role chat LLM. Instead, integrate them through four dedicated channels:

1. **Agent Tools**: Enable the **Decision Models** tool category on a main role or delegated sub-role for batch screening, classification, or evaluation queries during agent tasks.
2. **RSI Objective Judge**: Attach a decision model in Recursive Self-Improvement to blend objective rule scores with teacher scores and enable **Veto** on non-negotiable criteria.
3. **Scheduled Decision Evaluation**: Create a **Decision Evaluation** scheduled task to run automated release-gate checks downstream of retraining or monitor accumulated low-confidence records.
4. **CLI & Local HTTP API**: Invoke via `modx service` from scripts or call `POST /v1/systemone` directly over local HTTP.

See [Loading & Invocation](./usage.md) for setup details.

## Limitations

- **Base Model Architecture**: **Decision Fine-Tuning** currently supports local Hugging Face **Qwen3.5** family base models only.
- **Input Modalities**: Plain text and JSON data only; images, audio, video, and binary file attachments are not supported.
- **Export Format**: Must be merged and exported as a standalone GGUF model; standalone LoRA adapter export is not supported.

## Next Steps

- [Preparing Decision Data](./data.md): Configure **Decision Rules** and build `train`, `eval`, and `test` datasets.
- [Training & Export](./training.md): Run **Decision Fine-Tuning** and export merged GGUF models.
- [Decision Evaluation & Release Gate](./evaluation.md): Verify accuracy, calibration, and latency on held-out test sets.
- [Loading & Invocation](./usage.md): Load in Model Center and connect to Agents, RSI, Scheduled Tasks, or CLI.
