# Command Reference

> v1.2.2
> 2026-12

This page summarizes global flags, exit codes, and all top-level subcommands in ModxAI CLI (`modx`). Run `modx <command> --help` or `modx <command> <subcommand> --help` in your terminal to inspect full flag details for any command.

## Global Flags

Most subcommands accept the following global flags:

| Flag | Description |
| --- | --- |
| `--json` | Emit machine-readable JSON output for scripts and programmatic parsers |
| `--verbose` | Print detailed diagnostic and execution logs |
| `--data-dir DIR` | Override the default `ModxAI-CLI` user data directory |
| `--version` | Print the installed `modx` version |
| `-h`, `--help` | Show command usage and flag descriptions |

## Exit Codes

Automation scripts and external agents can branch reliably on process exit codes:

| Exit Code | Meaning |
| :---: | --- |
| `0` | Completed successfully |
| `1` | General execution error |
| `2` | Invalid CLI usage, mutually exclusive flags, or missing initialization (e.g., license not yet accepted) |
| `3` | Permission denied or target path outside authorized workspace scope |
| `4` | Local background engine, service, or requested model is unavailable |
| `5` | Wait timeout exceeded (e.g., `--timeout` reached) |
| `6` | Run paused awaiting human tool approval or clarifying-question response |
| `130` | Interrupted by signal (e.g., `Ctrl+C`) or broken output pipe |

## Top-Level Commands Overview

| Command | Purpose |
| --- | --- |
| `chat` | Run a single-turn or session-based direct model chat (supports KB retrieval, prompt templates, attachments, and streaming) |
| `exec` | Submit a one-shot agent task and wait for completion (add `--detach` for asynchronous background execution) |
| `run` | Inspect, stop, steer mid-run, respond to approvals/questions, read output files, or watch multiple runs |
| `session` | Create, inspect, compact, archive, and batch-clean local sessions |
| `model` | Register, probe, load, or unload local models, and list LAN and online models |
| `preset` | List, create, edit, import, or export agent runtime presets |
| `service` | List and invoke internal app services (data processing, training, RSI, scheduled tasks, decision models) |
| `setup` | Accept license, configure models and credentials, and install or upgrade Python environments |
| `daemon` | Start, inspect, or stop the local background engine |
| `logs` | View or follow live engine and task logs |
| `update` | Check for updates, upgrade, roll back, or repair an installation |
| `rpc` | Start a persistent JSON-RPC 2.0 server over stdio |
| `mcp-serve` | Expose ModxAI capabilities to external MCP clients over stdio |
| `kb` | List, import, or remove registered local knowledge bases |
| `skill` | List and inspect local Skills |
| `tool` | List built-in tool groups and their runtime environment readiness |
| `mcp` | Add, test, authorize, enable, or disable external MCP servers |
| `language` | View or change the CLI display language |

## `chat`: Direct Model Chat

Send a chat request directly to a local, LAN, or online model without starting the agent tool loop (pass `-` to read from `stdin`, or use `--prompt-file FILE`; for the interactive chat UI, run `modx --chat`).

| Common Flags | Description |
| --- | --- |
| `--session SESSION_ID` / `--ephemeral` | Continue inside an existing chat session, or use a disposable session omitted from history (choose one) |
| `--model NAME_OR_REF` / `--backend {auto,local,lan,online}` / `--credential ID` | Select the model, inference backend, or saved online/LAN credential ID |
| `--attach PATH` | Attach workspace files or media attachments (repeatable) |
| `--system-prompt TEXT` / `--template-id ID` | Override the system prompt for this turn, or apply a saved chat prompt template |
| `--kb COLLECTION` / `--no-kb` | Attach a local knowledge base for this turn, or explicitly disable KB retrieval |
| `--retrieval-method` / `--rag-topk` / `--rag-score-threshold` / `--max-context-length` | Override KB retrieval method and recall parameters per call |
| `--output-format {text,json,stream-json}` / `-o PATH` | Emit plain text, a full JSON object, or JSONL streaming events, or write the full reply to a file |
| `--temperature` / `--max-tokens` / `--top-p` / `--top-k` / `--min-p` / `--repeat-penalty` / `--presence-penalty` / `--frequency-penalty` / `--seed` / `--thinking` | Override sampling parameters and thinking depth for this turn |
| `--timeout` / `--model-wait-timeout` / `--idempotency-key` | Set wait timeout, single-model queue wait timeout (seconds), or a unique request key to avoid duplicate generation on retries |

## `exec`: Submit Agent Tasks

Pass the prompt either as a positional argument (use `-` to read from `stdin`) or via `--prompt-file FILE` (mutually exclusive).

| Common Flags | Description |
| --- | --- |
| `--session ID` / `--ephemeral` | Continue inside an existing session, or use a disposable session omitted from session history (choose one) |
| `--workspace DIR` | Set the workspace root directory for the run |
| `--preset ID` / `--preset-name NAME` / `--no-preset` | Apply a specific preset, or explicitly bypass presets |
| `--model NAME_OR_REF` / `--backend {auto,local,lan,online}` / `--credential ID` | Select the model, inference backend, or saved credential ID for this run |
| `--context-size TOKENS` | Set the model context window size for this run (`0` uses automatic sizing) |
| `--mode {ask,yolo}` | Pause for confirmation on sensitive actions (`ask`), or auto-approve (`yolo`) |
| `--isolated` | Exclude workspace instructions, personal memories, working notes, default MCPs, Skills, KBs, and evaluation role |
| `--read-only` / `--add-dir DIR` | Enforce OS-level read-only sandboxing; `--add-dir` mounts up to 10 extra read-only reference directories |
| `--security-profile {balanced,permissive,strict,local_only}` | Select network and security boundary profile |
| `--allow-terminal-network` | Permit network access inside shell tool commands (disabled by default) |
| `--output-format {text,json,stream-json}` | Emit plain text, a single JSON object, or line-delimited JSONL streaming events |
| `--json-schema FILE_OR_JSON` / `-o PATH` | Validate final output against a JSON Schema and write clean output directly to `PATH` |
| `--detach` | Submit asynchronously in the background and return `run_id` immediately |
| `--timeout` / `--run-timeout` / `--stall-timeout` / `--model-wait-timeout` | Set client wait timeout, total run cap, no-progress stall timeout, and single-model queue wait timeout (seconds) |
| `--temperature` / `--max-tokens` / `--top-p` / `--top-k` / `--min-p` / `--repeat-penalty` / `--seed` / `--thinking` | Override sampling parameters, random seed, and thinking depth per run |

Run `modx exec --help` for tool allowlists, file attachments, and system-prompt override options.

## `run`: Inspect and Control Active Runs

When inspecting or controlling runs created by external callers across processes, pass `--host-id NAME` and `--allow-session SESSION_ID` as needed.

| Subcommand | Description |
| --- | --- |
| `run get <RUN_ID>` | Show current status and output summary for a run |
| `run list` | List runs with optional `--session`, `--active` / `--inactive`, `--state`, and `--limit` filters |
| `run stop <RUN_ID>` | Terminate an active run |
| `run steer <RUN_ID> "<instruction>"` | Send supplementary instructions to an active run (add `--attach PATH` to attach workspace files) |
| `run respond <RUN_ID>` | Resolve a run paused with exit code `6` using `--interaction ID` and `--action {answer,continue,approve,approve_with_network,reject,stop}` (pass `--answers-json` for multiple-choice questions) |
| `run watch <RUN_ID...>` | Watch one or more background runs (`--all` waits for all runs by default; `--any` returns when the first completes) |
| `run file <RUN_ID> <FILE_ID>` | Read or export files produced by a run (supports `--max-bytes`, default `262144`) |

## `session`: Manage Sessions and Context

| Subcommand | Description |
| --- | --- |
| `session create` | Create an empty session with `--workspace`, `--title`, `--preset` / `--preset-name`, `--mode`, or `--model` |
| `session list` | List sessions with `--search`, `--archived`, `--workspace`, `--host-id`, or `--include-ephemeral` |
| `session context <SESSION_ID>` | Query token usage and remaining context window capacity for a session |
| `session compact <SESSION>` | Manually compact history on an idle session (`--keep-recent N`, `1–200`, keeps recent turns intact) |
| `session clean` | Batch-clean old sessions with `--ephemeral`, `--archived`, `--older-than 7d`, `--workspace`, `--dry-run`, and `-y` (scripts must pass `-y` plus at least one filter) |
| `session messages <SESSION>` | Print the full message transcript of a session |
| `session update-config <SESSION>` | Update model or runtime settings on an idle session |
| `session show` / `rename` / `archive` / `unarchive` / `delete` | Inspect metadata, rename, archive, unarchive, or delete a session |

## `model`: Manage Local, LAN, and Online Models

| Subcommand | Description |
| --- | --- |
| `model list` | List configured models, optionally filtered by `--backend` (`local`, `lan`, `online`, `decision`) |
| `model status` | Show currently loaded local models and active inference endpoints |
| `model register <PATH>` | Register a local model file or directory read-only in place (`--name`, `--category`, `--mmproj`, `--schema`) |
| `model probe <MODEL>` | Test connectivity and inspect context window limits |
| `model load <MODEL>` | Load a local model with optional `--context-size`, `--ttl` (idle auto-unload in seconds, `60–86400`), `--wait-timeout`, or `--no-wait` |
| `model cancel` / `model unload` | Cancel an in-progress model load or unload a loaded model to free memory |
| `model detail [MODEL]` / `model config [MODEL]` | Inspect model parameters, or configure context size, concurrency slots, add-ons (`--addon`), extra params (`--param`), and `--reset` |
| `model import-lora <BASE_MODEL> <PATH>` / `model loras` / `model delete-lora` | Import, list, or remove LoRA adapter registrations for a base model |
| `model remove` / `model delete` | Remove a model registry entry while keeping original files on disk (supports `-y`) |

## `preset` and `service`

- **`preset`**: Supports `list`, `show`, `select` (set default), `create` (`--from-preset`, `--from-session`, `--file`), `update`, `edit`, `delete`, `export` (`-o FILE`), and `import`.
- **`service`**: Invoke internal application modules directly without opening a chat session:
  - `service list [--module <name>]`: List available service actions across `dataset`, `training`, `rsi`, `schedule`, `decision`, and notifications.
  - `service describe <ACTION_ID>`: Inspect the input parameter schema for an action.
  - `service invoke <ACTION_ID>`: Execute an action via `--params-json` or `--params-file`; pass `--request-key <unique_key>` on write operations to prevent duplicate execution on retries.
  - `service receipt <REQUEST_KEY>` / `service respond <REQUEST_KEY>`: Check execution receipts or approve/reject pending confirmations (`--decision {approve,reject}`).

## `setup`, `daemon`, `logs`, and Extensions

- **`setup`**:
  - Initial setup & runtimes: Run without flags for the interactive setup wizard; `--list` prints a configuration summary; `--accept-license` records license consent; `--local-model <FILE>` registers a local model; `--install-runtime` installs local inference libraries; `--install-env <all|agent|tts|code>` installs Python components (Linux also supports `vllm`; supports `--mirror {PYPI,ALIYUN,TENCENT}` and `--upgrade-env`).
  - Local database recovery key (mutually exclusive; cannot be combined with `--list` or other `setup` flags):
    - `modx setup --generate-recovery-key`: Generate or rotate the self-held recovery key for the CLI local database (displayed once; rotating an existing key prompts for confirmation interactively, or requires `--yes` in non-interactive or `--json` mode).
    - `modx setup --verify-recovery-key`: Read-only check verifying that a backed-up recovery key matches the current database.
    - `modx setup --unlock-recovery`: Unlock a locked local database after a device environment change and rebind it to the current machine.
    - Verification and unlock never accept plaintext secret flags; they read from a hidden terminal prompt by default, or via `--recovery-key-env <VAR_NAME>` in non-interactive or `--json` mode (disallowed with `--generate-recovery-key`).
- **`daemon` & `logs`**: `daemon start` / `status` / `stop` / `list` manages the background engine; `logs [--follow]` prints or tails runtime logs.
- **`kb`, `skill`, `tool`, and `mcp`**:
  - `modx kb`: `list` registered knowledge bases, `import <PATH>` a desktop-built `*_meta.json` or index folder, or `delete [-y]`.
  - `modx skill`: `list` available Skills and `inspect` definitions.
  - `modx tool`: `list` built-in tool groups and environment readiness.
  - `modx mcp`: `list`, `add`, `update`, `remove`, `enable`, `disable`, `test`, `reconnect`, and `auth`; pass sensitive credentials via `--env-file`, `--header-file`, `--bearer-token-file`, or `*-stdin` flags so secrets never appear in shell history.

## Related Documentation

- [ModxAI CLI Overview & Installation](./overview.md)
- [Interactive Terminal (TUI)](./tui.md)
- [External Agent Integration](./external-agents.md)
- [Parallel Runs & Delegation](./delegation.md)
- [LAN Inference](./lan.md)
- [Use Studio Features from an Agent](../agent/app-services.md)
