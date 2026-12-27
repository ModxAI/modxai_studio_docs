# Use Studio Features from an Agent

> v1.2.2
> 2026-12

With Application Service tools enabled, an agent can query or launch data processing, model training, GGUF quantization & export, LoRA adapter import, Recursive Self-Improvement (RSI), scheduled tasks, and decision model operations directly inside a conversation—checking background progress and results without manual switching across screens.

## Getting Started

1. In the Agent Workbench, click the wrench icon in the header to open tool selection for the main role or a delegated sub-role.
2. Expand the desired category, such as **Data Processing**, **Scheduled Tasks**, or **Decision Models**. Select read tools if you only want status lookups; enable the corresponding action tools if the role should also launch jobs or update configurations, then confirm and return to chat.
3. State the target files or preset, output folder, and whether to start immediately. Before launching long-running training jobs or modifying schedules, ask the agent to summarize its proposed parameters so you can verify them first.
4. Review and approve any directory authorization or confirmation prompts. Once a long-running job moves to the background, its live progress appears as a compact single-line status card in the conversation, and you can follow final results anytime in the [Inbox](./inbox.md).

Example: *"List the available text processing presets first. After I choose one, check the input and output paths for the Markdown documents in my workspace without starting the run."*

## Decision Models Tools (New in 1.2.2)

Expand the **Decision Models** tool category to enable any of the following tools (see [Loading & Invocation](../decision/usage.md) for complete workflows):

| Tool | Type | Purpose |
| --- | --- | --- |
| **Find Decision Models** | Read | Inspect registered decision models in Model Center, load status, and bound judgment rules |
| **Run Decision Judgment** | Read | Evaluate plain text or JSON payloads against a decision model (auto-loads on demand if unloaded), returning structured answers and confidence scores |
| **Start Decision Evaluation** | Action | Launch a test-set evaluation pass and check results against release gate thresholds |
| **Get Evaluation Results** | Read | Inspect evaluation progress, accuracy and latency metrics, gate pass/fail status, and error summaries |

Note: Available actions depend on the role's enabled tool scope and directory permissions; training and RSI runs still require their corresponding local runtime environments and models. An **Accepted** status indicates the background job was queued, not that execution has finished.
