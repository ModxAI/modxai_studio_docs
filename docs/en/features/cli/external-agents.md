# External Agent Integration

> v1.2.2
> 2026-12

If you work daily in terminal coding assistants, MCP-compatible external agents, or custom automation pipelines, ModxAI CLI lets you invoke local and LAN models, the shared agent runtime, and internal application services—including data processing, fine-tuning, recursive self-improvement (RSI), scheduled tasks, and decision models—directly from your scripts or external host.

External invocations run without launching the desktop GUI and are not locked into mutable UI presets; every call can specify explicit model selection, workspace scope, OS-level read-only sandboxing, and JSON Schema contracts.

## Common Integration Patterns

- Offload bulk code pre-screening, document classification, or sensitive local document analysis from an upstream coding assistant to local or LAN models in parallel, returning only compact validated summaries.
- Enforce strict JSON Schema validation in CI pipelines or batch scripts and write pure JSON results directly to output files.
- Chain dataset curation, LoRA or decision-model fine-tuning, RSI evaluation, and scheduled jobs programmatically via `modx service`.
- Attach ModxAI as a persistent local capability layer for external clients over standard MCP (`stdio`) or JSON-RPC 2.0.

## One-Shot Execution (`modx exec` and `modx chat`)

Shell scripts and automated pipelines support two one-shot entrypoints: use `modx exec` when the model needs autonomous tool calls, workspace file access, or JSON Schema output validation; use `modx chat` for lightweight direct Q&A or knowledge-base replies without an agent tool loop (also supports `--session`, `--kb`, `--output-format {text,json,stream-json}`, and `-o`).

Common automation output flags for `modx exec`:

- `--output-format json`: Emit a single structured JSON response upon completion.
- `--output-format stream-json`: Stream line-delimited JSONL status, tool-call, and completion events in real time.
- `--json-schema <file_or_json>`: Validate the final response against a JSON Schema contract.
- `-o <path>`: Write the final response or validated JSON directly to `<path>` without mixing progress logs.

When concurrent scripts share a single local GPU or unified-memory model slot, pass `--model-wait-timeout <seconds>` so incoming runs queue until the model becomes available, and set `--stall-timeout <seconds>` to terminate stalled runs cleanly.

## Execution Isolation and Read-Only Boundaries

When an external orchestrator dispatches subtasks, combine these flags to guarantee a clean context and prevent accidental edits to your main repository:

| Flag | Purpose |
| --- | --- |
| `--ephemeral` | Run in a disposable session omitted from saved session history (mutually exclusive with `--session`) |
| `--isolated` | Exclude global workspace instructions, personal memories, working notes, default MCPs, Skills, KBs, and evaluation role |
| `--read-only` | Enable the OS-level read-only sandbox and strip write-capable tools (disables shell execution if OS sandboxing is unavailable) |
| `--add-dir <dir>` | Mount additional read-only reference directories (repeatable, up to 10) so subtasks can inspect a main repository safely |
| `--security-profile <profile>` | Select network and security policy: `balanced` (default), `permissive`, `strict`, or `local_only` |
| `--allow-terminal-network` | Shell commands run without network access by default; pass explicitly only when terminal networking is required |

## Background Concurrency and Mid-Run Control

### Parallel Submission and Unified Watching

To inspect multiple modules concurrently, add `--detach` to submit asynchronous background runs and collect each `run_id`, then wait with `modx run watch`:

- `modx exec --detach ... --json`: Submit a background run and return `run_id` immediately.
- `modx run watch <run_id_1> <run_id_2> --all`: Wait until all runs finish (or pause awaiting confirmation; default).
- `modx run watch <run_id_1> <run_id_2> --any`: Return as soon as any single run finishes for incremental pipeline consumption.

If `run watch` reaches `--timeout`, only the watcher process exits—background runs continue executing normally.

### Mid-Run Supplementary Instructions (`modx run steer`)

In headless CLI mode, submitting a second `exec` against an active session is rejected. To refine scope or send supplementary instructions to an active run, use `run steer`:

```sh
modx run steer <run_id> "Skip integration test fixtures and focus on core domain modules"
```

Append `--attach <relative_path>` to attach workspace reference files alongside your instruction.

### Resolving Approvals and Questions (Exit Code `6`)

In `--mode ask`, when a run pauses for tool approval or asks a clarifying question, `modx exec` or `modx run watch` returns exit code `6`. Extract `run_id` and `interaction_id` from the JSON output and respond with `modx run respond`:

```sh
# Approve a pending tool operation (replace approve with approve_with_network to allow network access for that command once)
modx run respond <run_id> --interaction <interaction_id> --action approve

# Answer a multiple-choice clarifying question
modx run respond <run_id> --interaction <interaction_id> \
  --action answer --answers-json '[{"question_id":"q1","option_id":"o1"}]'

# Reject a tool operation or decline/skip a clarifying question
modx run respond <run_id> --interaction <interaction_id> --action reject
```

Re-run `modx run watch <run_id>` afterward to await completion.

## Direct App Module Control (`modx service`)

Without starting a chat session, you can list and invoke internal modules across data processing, model training, RSI, scheduled tasks, and decision models:

```sh
# 1. List available actions (filter by --module: dataset, training, rsi, schedule, decision)
modx service list --json

# 2. Inspect input parameters for an action
modx service describe schedule.list --json

# 3. Invoke the action
modx service invoke schedule.list --params-json '{}' --json
```

For state-changing operations such as creating tasks or starting training runs, pass a unique `--request-key <key>` to prevent duplicate execution across script retries. If an action requires confirmation, approve or reject it via `modx service respond <request_key> --decision approve` (or `reject`).

## Persistent Transports: MCP and JSON-RPC

- **`modx mcp-serve`**: Connects ModxAI to MCP-compatible external clients (such as Claude Code) over standard MCP `stdio`, exposing agent run tools, application service tools, and direct chat tools (`chat_send`, `chat_get`, `chat_stop`, `chat_session_*`).
- **`modx rpc`**: Starts a persistent JSON-RPC 2.0 server over `stdio` covering `run.*`, `session.*`, `chat.*`, `model.*`, and `service.*` methods for custom orchestrators consuming streaming events (add `--allow-any-workspace` when cross-workspace operation is needed).

### Sample MCP Client Configuration

Add the following entry to your project `.mcp.json` or your client's `mcpServers` configuration:

```json
{
  "mcpServers": {
    "modxai": {
      "command": "modx",
      "args": [
        "mcp-serve",
        "--host-id",
        "external-agent",
        "--allow-workspace",
        "/path/to/your/workspace",
        "--security-profile",
        "balanced"
      ]
    }
  }
}
```

If your MCP client launches subprocesses without loading your system `PATH`, set `"command"` to the actual absolute path of the `modx` executable (see [ModxAI CLI Overview & Installation](./overview.md#default-directory-layout) for platform default paths).

Key startup flags:

| Flag | Description |
| --- | --- |
| `--host-id <name>` | Assigns a stable caller identifier so sessions and runs created by this client remain queryable across restarts |
| `--allow-workspace <dir>` | Authorizes workspace root directories (repeatable; defaults to the current working directory only) |
| `--allow-session <SESSION_ID>` | Grants access to a specific pre-existing local session |
| `--security-profile <profile>` | Network and security boundary profile (`balanced`, `permissive`, `strict`, `local_only`) |
| `--allow-terminal-network` | Permits network access inside shell tool commands (disabled by default) |
| `--allow-session-mutation` | Permits modifying saved configurations on existing sessions (disabled by default) |
| `--allow-model-admin` | Permits loading, unloading, or modifying local model registrations (disabled by default) |

### Least-Privilege Defaults

To protect local files and settings, `modx` enforces four default safeguards on external channels:

1. **Privileged Flags Off by Default**: Shell networking, existing-session configuration edits, and model loading/unloading are disabled by default in `mcp-serve` and `rpc` unless explicitly opted in at launch.
2. **No External Auto-Approval**: When a high-risk tool confirmation is triggered, external models cannot auto-approve it over the MCP channel—explicit human approval in the host client or local terminal is required.
3. **Global MCP Registry Protection**: External callers can invoke locally registered MCP tools but cannot add, remove, or reconnect global MCP servers.
4. **Registered Models Only**: Per-run flags only accept locally registered models or configured providers, preventing arbitrary unapproved API endpoints or keys from redirecting local data.

## Script Orchestration Examples

### Example 1: Isolated Read-Only Code Review with Schema-Validated JSON

```sh
modx exec \
  --ephemeral \
  --isolated \
  --read-only \
  --mode yolo \
  --model "your-model-name" \
  --workspace ./review-slice \
  --add-dir ./main-repo \
  --prompt-file ./review-brief.md \
  --json-schema ./review-verdict.schema.json \
  --model-wait-timeout 180 \
  --stall-timeout 300 \
  --output-format stream-json \
  -o ./verdict.json > ./run.jsonl
```

### Example 2: Parallel Directory Processing and Ephemeral Session Cleanup

```sh
# 1. Dispatch two isolated background runs and capture run_id values
RUN_A=$(modx exec --detach --ephemeral --isolated --host-id batch-1 \
  --mode yolo --model "your-model-name" --workspace ./slice-a \
  --prompt-file ./task-a.md --model-wait-timeout 180 --json | python3 -c "import sys,json; print(json.load(sys.stdin)['run_id'])")

RUN_B=$(modx exec --detach --ephemeral --isolated --host-id batch-1 \
  --mode yolo --model "your-model-name" --workspace ./slice-b \
  --prompt-file ./task-b.md --model-wait-timeout 180 --json | python3 -c "import sys,json; print(json.load(sys.stdin)['run_id'])")

# 2. Wait for both runs to finish
modx run watch "$RUN_A" "$RUN_B" --all --host-id batch-1 \
  --stall-timeout 300 --output-format stream-json > ./watch.jsonl

# 3. Clean up ephemeral session records for this batch
modx session clean --ephemeral --host-id batch-1 -y --json
```

## Related Documentation

- [ModxAI CLI Overview & Installation](./overview.md)
- [Command Reference](./commands.md)
- [Parallel Runs & Delegation](./delegation.md)
- [LAN Inference](./lan.md)
- [Use Studio Features from an Agent](../agent/app-services.md)
- [MCP Overview](../mcp/overview.md)
