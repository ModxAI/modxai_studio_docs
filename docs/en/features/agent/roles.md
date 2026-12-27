# Role Configuration

> v1.2.2
> 2026-12

The agent uses a multi-role collaboration architecture, where each role handles different aspects of a task. This topic describes the purpose and configuration of each role.

Open **Runtime Settings** (gear icon) at the top right of the agent page.

## Table of Contents

- [Role Overview](#role-overview)
- [Main Role](#main-role)
- [Evaluate Role](#evaluate-role)
- [Summary Role](#summary-role)
- [Memory Role](#memory-role)
- [Security Role](#security-role)
- [Custom Roles](#custom-roles)
- [Common Configuration Items](#common-configuration-items)

---

## Role Overview

| Role | Core Responsibility | Default Status | Tool Permissions |
|------|--------------------|----------------|------------------|
| Main Role | Reasoning, tool orchestration, final response | Required | All optional |
| Evaluate Role | Review response quality, provide feedback | Disabled by default on new configs | Limited tools by default |
| Summary Role | Context compression, auxiliary summarization | Disabled by default | Limited tools by default |
| Memory Role | Fuzzy memory search (fine-tuned model) | Disabled by default | Tools prohibited |
| Security Role | High-risk content pre-screening | Disabled by default | Tools prohibited by default |
| Delegate Role | Execute delegated subtasks | Added on demand | Independently configurable |

---

## Main Role

**The main role is the only required role.** Without a configured model for the main role, new sessions cannot be created or messages sent.

### Core Responsibilities

- Understand user task objectives and break them down into execution steps
- Select appropriate tools to complete tasks
- Generate final responses
- Delegate subtasks to sub-roles in parallel as needed

### Connection Types

The main role supports three model connection methods:

| Type | Description | Configuration Notes |
|------|-------------|-------------------|
| **Local** | Use imported local models from the model library | Select model category -> Select specific model |
| **Online** | Connect to cloud providers via API Key | Select provider -> Bind API credentials -> Select model |
| **LAN** | Connect to model services on the local network | Enter service URL |

### Recommended Models

- **Qwen3.5 Series** (9B+): First choice, strong tool-calling and instruction-following capabilities.
- Choose a model for your task and hardware. For long tasks, a 32K context is a starting recommendation, not a universal minimum.
- Quantization format Q4_K_M or higher recommended.

### Default Inference Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| Temperature | 0.6 | Controls response randomness |
| Max Generation Length | 0 (auto) | 0 means auto-calculated as 30% of context |
| Max Tool Rounds | -1 (unlimited) | Unlimited by default on new configs; set to `0` to disable tools |
| Inference Timeout | 600 s | Maximum wait time per inference |
| Streaming Output | Enabled | Real-time content display |
| Thinking Mode | Enabled | Supports model-native thinking blocks |

---

## Evaluate Role

**Disabled by default on newly created configurations** (existing saved presets retain their previous toggle), responsible for reviewing the quality of the main role's formal response when enabled.

### Core Responsibilities

- Evaluate whether the response meets user requirements
- Check logical completeness and factual accuracy
- Suggest modifications or request regeneration
- Release the response only when quality standards are met

### Configuration Notes

- Disabled by default on new configs starting in 1.2.2; enable manually in role parameters when strict quality review is required.
- Leaving it disabled skips end-of-turn review overhead for faster everyday responses.
- Inference parameters are conservative (temperature 0.6) to ensure evaluation consistency.
- Tool rounds limited to 5.
- Streaming output not supported.
- If no model is specified, automatically uses the main role's model.

---

## Summary Role

**Disabled by default**, used for context compression and auxiliary summarization.

### Core Responsibilities

- Compress historical messages when conversation length approaches the model's context window
- Generate context summaries that can be used for continued execution
- Reduce memory and computation overhead of long conversations

### Configuration Notes

- HF / Online / LAN standard models recommended (e.g., small summarization models)
- Default temperature 0.4, conservative to ensure summary quality
- Streaming output not supported
- Recommended for long-task scenarios
- If no model is specified, automatically uses the main role's model

---

## Memory Role

**Disabled by default**, used for fuzzy memory search based on a fine-tuned memory model.

### Core Responsibilities
- Assist the main role with fast fuzzy memory matching.

### Important Constraints

> The memory role has the following hard constraints:
> - **Can only use local models**, does not support online or LAN.
> - **Tools are prohibited** (tool rounds fixed to 0).
> - **Streaming output is not supported**.
> - A specially fine-tuned memory model is needed for optimal performance.
> - Supports loading LoRA adapters.

### Invocation

The memory role is invoked on demand by the main role. No manual operation is required — once enabled, the agent automatically queries memory when needed.

---

## Security Role

**Disabled by default**, used for pre-screening high-risk content.

### Core Responsibilities

- Review user input for prompt injection
- Detect malicious code or sensitive information in tool output
- Assess risk of external content obtained from the web

### Security Review Mechanism

The system uses **two-layer security detection**:

1. **Logic-based detection**: Profanity filtering, structure corruption detection
2. **Security role model detection**: When the security role is enabled, a model performs in-depth review

### Configuration Notes

- When enabled, high-risk tools go through security review first.
- Execution pauses when risk is detected, pending user confirmation.
- Default temperature 0.2, max generation length 2048.
- Streaming output not supported.
- If no model is specified, automatically uses the main role's model.

---

## Custom Roles

Write the role’s job in its system prompt. The main role hands it a subtask, or you call it by role name. This stays inside the current task.

### Use Cases

- Code Review: Delegate to an independent read-only reviewer role
- Multi-language Translation: Delegate to dedicated translation sub-roles in parallel
- Multi-perspective Analysis: Combine specialized models across different subtasks

### Configuration Notes

- Click **Add Role** to create a delegated sub-role.
- Each sub-role can independently configure models, system prompts, permitted tools, **Read-Only Mode**, **Isolated Mode**, and **Output Schema**; the main role configures **Concurrency Limit** (`4` by default, range `1–16`).
- Newly created main roles and delegated sub-roles enable **Thinking** by default; **Max Tool Rounds** (`100` default for sub-roles) is located under the role's **Toolset** settings, and **Inference Timeout** defaults to `600` seconds.
- For low-latency objective rule checks, you can also bind a local decision model to **Reply Evaluation** or **Safety Review** under **Runtime Settings → Decision Acceleration**, offloading or replacing heavier LLM Evaluation and Security roles.
- The main role can dispatch multiple background subtasks to sub-roles in parallel, steer active subtasks mid-run, or cancel individual subtasks; see [Task Delegation & Background Tasks](./delegation.md).

> Note: When the main role occupies the local `llama.cpp` LLM, sub-roles must reuse that same local model or switch to HF, Online, or LAN backends. Delegation depth is limited to a single level (sub-roles do not delegate further).

---

## Common Configuration Items

Each role supports the following configuration items:

### Model Selection

| Item | Description |
|------|-------------|
| Backend Type | Local model category (LLM / Multimodal / HF Standard) or online protocol |
| Model | Specific model selection |
| LoRA Mount Point | Attach a LoRA fine-tune adapter to the local model |
| Online Provider | Online model service provider |
| API Credentials | Bound API Key |
| LAN Address | Service URL for LAN mode |

The online backend calls cloud models with the OpenAI-compatible Chat Completions protocol. Providers shown in the interface include DeepSeek and OpenRouter. The OpenAI and Claude cache options in Advanced Settings only affect prompt caching for those providers.

### Prompt

| Item | Description |
|------|-------------|
| Role Prompt Template | Preset role behavior template |
| System Prompt | Custom role behavior instructions |

### Core Parameters

| Parameter | Description | Default |
|-----------|---------|-------------|
| Enable Tools | Whether to allow the role to call tools | Enabled |
| Temperature | Controls response randomness | 0.6 |
| Max Generation Length | Single task maximum token count (0=auto) | 0 |
| Max Context Length | Single task maximum context length (0=no limit) | Empty |

> Note: This control is the quick adjustment of the local model's context length for that role. You do not have to go back to the model library first. Empty means do not override the library setting. `0` means no limit. For long tasks, start with 32K if supported by the model and available resources.

### Advanced Inference Parameters

| Parameter | Description | Main Role Default |
|-----------|---------|-------------|
| Max Tool Rounds | Maximum tool call rounds per task (`-1` = unlimited, `0` = disable tools) | -1 (sub-role default: 100) |
| Inference Timeout | Maximum wait time per inference in seconds | 600 |
| Fast Mode | Skip feedback process before tool call | Disabled |
| Thinking Mode | On: the thinking trace stays in the reply. Off: the model does not produce a thinking trace | Enabled |
| Thinking Depth | Thinking level for a local model. A higher level is slower. The highest level is Max | — |
| KV Cache / MTP | Inference-tuning parameters for local LLMs and multimodal models | — |
| Read-Only Mode | Restrict role to read-only operations without modifying workspace files (main & sub-roles) | Disabled |
| Isolated Mode | Exclude workspace instructions, personal preferences, and long-term memories (main & sub-roles) | Disabled |
| Concurrency Limit | Maximum simultaneously active delegated sub-roles (main role only, `1–16`) | 4 |
| Output Schema | Validate the role's final response against a JSON Schema (main & sub-roles) | Empty |

### Toolset Configuration

Each role can independently select allowed tools. Supports two modes:

- **Automatic Selection**: Dynamically select the most suitable tool within the selected tool range at runtime
- **Fixed Loading**: Always load all selected tools

> Note, the tools available during task execution strictly follow the selected range. Neither automatic selection nor tool discovery will call unselected tool groups.


### MCP Tools

MCP tools can be configured for the main and delegated roles. Connect a service in **Settings → MCP**, then select tools under the role’s **Tool Set → Configure Tools**. Delegated calls require both the main role and the delegated role to enable tools and select the required MCP tools. With existing selections, the button reads “N selected”. See [Using MCP in Agents](../mcp/agent-tools.md).
