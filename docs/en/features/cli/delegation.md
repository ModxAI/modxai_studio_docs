# Parallel Runs & Delegation

> v1.2.2
> 2026-12

When running multi-module or long-horizon tasks from the command line, ModxAI supports two complementary parallel patterns: an external agent or script can orchestrate multiple background `modx` runs directly, or you can hand a high-level goal to a ModxAI main role that delegates subtasks concurrently to internal sub-roles.

## Pattern 1: External Agent or Script Orchestrating Concurrent Runs

When an upstream coding assistant or automation script has already partitioned a job, submit multiple independent background tasks with `modx exec --detach` and wait on them together via `modx run watch`:

1. **Dispatch Concurrent Background Runs**: Passing `--detach` returns `run_id` immediately without blocking your shell. Assign a shared `--host-id` for batch tracking, and combine `--ephemeral`, `--isolated`, and `--read-only` for read-only inspection tasks:

   ```sh
   # Run 1: Read-only audit of module A
   modx exec --detach --ephemeral --isolated --read-only --host-id review-batch \
     --mode yolo --model "<model_name>" --workspace ./module-a --add-dir . \
     --prompt-file ./brief-a.md --model-wait-timeout 180 --json

   # Run 2: Read-only audit of module B
   modx exec --detach --ephemeral --isolated --read-only --host-id review-batch \
     --mode yolo --model "<model_name>" --workspace ./module-b --add-dir . \
     --prompt-file ./brief-b.md --model-wait-timeout 180 --json
   ```

2. **Watch Runs Together**: By default `--all` waits until every run completes (or pauses for approval); switch to `--any` to process results incrementally in completion order:

   ```sh
   modx run watch <run_id_1> <run_id_2> --all --host-id review-batch \
     --stall-timeout 300 --output-format stream-json > ./progress.jsonl
   ```

3. **Steer or Stop Individual Runs Mid-Execution**: Run `modx run steer <run_id> "<instruction>"` to refine an active job's scope on the fly, or `modx run stop <run_id>` to cancel a single run without affecting sibling runs.

## Pattern 2: Internal Parallel Delegation via ModxAI Sub-Roles

If you prefer not to partition tasks manually in external scripts, configure specialized delegated sub-roles inside ModxAI and let the main role coordinate them automatically:

1. Launch `modx` and enter `/agent` to open runtime settings (or configure and save a preset in ModxAI Studio Desktop).
2. Add one or more delegated sub-roles with dedicated models, system prompts, tool scopes, and optional **Read-Only Mode** and **Isolated Mode** flags.
3. Verify permitted sub-roles and **Concurrency Limit** (`4` by default, `1–16`) on the main role.
4. Submit your task normally. While waiting for sub-roles to finish, the main role suspends automatically without consuming extra tool rounds or tokens; when running with `modx exec --output-format stream-json`, subtask start, completion, and cancellation events stream in real time.

For desktop configuration details and the **Background Tasks** panel, see [Task Delegation & Background Tasks](../agent/delegation.md).

## Practical Notes

- **Single-Level Delegation Depth & Acceleration Inheritance**: An internal main role can delegate to multiple sub-roles in parallel (newly created sub-roles enable **Thinking** by default), while sub-roles do not re-delegate to deeper layers. When **Decision Acceleration** is enabled, sub-roles automatically inherit **Web Filtering**, **File Filtering**, and **Safety Review** rules, while **Reply Evaluation** applies to the main role only.
- **Single Local Model Queueing**: When concurrent tasks share the same local chat model on one machine, inference requests are queued sequentially. Pass `--model-wait-timeout 180` (in seconds) when submitting parallel local runs, or distribute load across [LAN Inference](./lan.md) and online providers.

## Related Documentation

- [External Agent Integration](./external-agents.md)
- [Command Reference](./commands.md)
- [Interactive Terminal (TUI)](./tui.md)
- [LAN Inference](./lan.md)
- [Task Delegation & Background Tasks (Desktop)](../agent/delegation.md)
- [Role Configuration](../agent/roles.md)
