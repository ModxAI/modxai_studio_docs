# Task Delegation & Background Tasks

> v1.2.2
> 2026-12

When handling complex workflows that require parallel document research, module-by-module code inspection, or combining specialized models across steps, you can configure multiple **delegated sub-roles** in the Agent Workbench. The main role can dispatch subtasks concurrently in the background while allowing you to monitor progress, send supplementary instructions mid-run, or cancel individual subtasks independently.

## Step 1: Add and Configure Sub-Roles

1. Open the Agent Workbench and click **Runtime Settings** (gear icon) in the top-right corner.
2. In the roles section, click **Add Role** to create one or more delegated sub-roles, configuring each role's name, model, system prompt, and permitted tool scope.
3. Adjust the four collaboration settings below as needed, then click **Apply**:

| Setting | Scope | Default | Description |
| --- | --- | --- | --- |
| **Concurrency Limit** | Main role only | `4` (`1–16`) | Maximum number of delegated sub-roles running simultaneously; excess subtasks queue automatically |
| **Read-Only Mode** | Main & sub-roles | Off | Prevents workspace file modifications—recommended for code review, verification, and inspection sub-roles |
| **Isolated Mode** | Main & sub-roles | Off | Skips personal long-term memories, working notes, and global workspace instructions for a clean execution context |
| **Output Schema** | Main & sub-roles | Empty | Enforces a JSON Schema contract on the role's final response |

## Step 2: Parallel Execution and Mid-Run Control

Once sub-roles are configured, submit your goal directly to the main role:

- **Concurrent Background Dispatch**: The main role can dispatch multiple independent background subtasks in a single turn rather than waiting for each subtask serially.
- **Automatic Main-Role Suspension**: While waiting for sub-role results, the main role suspends automatically without consuming additional model tokens or main-role tool rounds, waking up as subtasks complete.
- **Mid-Run Supplementary Instructions**: If a running subtask needs narrower scope or updated criteria, the main role can send supplementary instructions directly to that subtask without restarting it.
- **Selective Subtask Cancellation**: Unneeded subtasks can be cancelled individually while the main role and sibling subtasks continue normally; stopping the main task terminates all associated background subtasks.

If a sub-role repeatedly executes identical unproductive actions, the runtime prompts it to adjust its approach; if it still makes no progress across retries, the sub-role stops automatically and reports completed findings and blockers back to the main role rather than looping indefinitely.

## Managing Background Tasks in Chat

Whenever delegated sub-role tasks or background waits are active in the current session, a collapsible **Background Tasks** panel appears at the bottom of the chat view (and hides automatically once all background tasks finish):

- **Collapsed View**: Displays the active subtask count and the countdown to the next status check on a single line.
- **Expanded View**: Lists each subtask's status (**Waiting**, **Running**, or **Cancelling**) and elapsed duration. Click **Cancel Task** beside any entry to terminate that individual subtask.

## Default Configuration Updates in 1.2.2

When [Decision Acceleration](../decision/usage.md) is enabled in Runtime Settings, delegated sub-roles automatically inherit **Web Filtering**, **File Filtering**, and **Safety Review** rules, while **Reply Evaluation** applies to the main role's final response only.

To support multi-role long-horizon workflows reliably, version 1.2.2 updates the defaults for **newly created sessions and presets** (newly created main roles and sub-roles enable **Thinking** by default; existing saved presets remain unchanged):

| Setting | New Default | Rationale |
| --- | --- | --- |
| Main Role **Max Tool Rounds** | `-1` (Unlimited) | Prevents long multi-step orchestration runs from stopping prematurely (`0` still disables tools) |
| Sub-Role **Max Tool Rounds** | `100` | Gives individual subtasks sufficient room to complete while bounding runaway loops |
| Main / Sub-Role **Inference Timeout** | `600` seconds | Accommodates large local models and extended thinking turns |
| **Evaluation Role** | Disabled by default | Removes extra end-of-turn review latency on everyday tasks; enable manually when strict quality review is required |

## Limitations

- **Single-Level Delegation Depth**: The main role can delegate to multiple sub-roles in parallel, but sub-roles cannot delegate further down to another sub-role layer.
- **Single Local Chat Model Slot**: When the main role occupies the locally loaded `llama.cpp` chat model, sub-roles must either share that same local model or use an online API, LAN endpoint, or HF Transformers backend.

For concurrent background orchestration from terminal scripts or external agents, see [Parallel Runs & Delegation](../cli/delegation.md).
