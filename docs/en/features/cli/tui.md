# Interactive Terminal (TUI)

> v1.2.2
> 2026-12

Running `modx` directly in your terminal opens the interactive terminal user interface (TUI)—designed for multi-turn conversations, instant model switching, workspace and knowledge-base linking, and handling tool approvals or clarifying questions in real time.

## Launch Options

| Command | Use Case |
| --- | --- |
| `modx` | Open the TUI in **Agent** mode and start a new session |
| `modx --chat` | Open the TUI directly in **Chat** mode (combinable with `-c`, `--session`, or `-i`) |
| `modx -c` (or `--continue`) | Resume the most recent session in the current directory |
| `modx --session <SESSION_ID>` | Open a specific session by ID (useful for taking over a paused background run) |
| `modx -i "<prompt>"` | Open the TUI and submit the initial prompt immediately |

Note: The three session target flags (`-c`, `--session`, `-i`) are mutually exclusive and cannot be combined with subcommands such as `chat`, `exec`, or `run`.

## Slash Commands

Typing `/` in the input box displays inline command completion hints.

### Everyday Commands

Typing `/` in the input box displays four top-level menu tabs horizontally (`/mode`, `/model`, `/link`, `/settings`):

| Command | Alias | Purpose |
| --- | --- | --- |
| `/mode [agent\|chat]` | `/chat` | Switch between **Agent** and **Chat** work modes (preserves input draft and `@` attachment snapshots automatically) |
| `/model [local\|lan\|online]` | `/m` | Switch the active model, or open the Local, LAN, or Online model manager |
| `/link [kb\|workspace]` | — | Attach a local knowledge base, or switch the active workspace directory in Agent mode |
| `/settings` | `/config` | Configure message send mode, Python runtime, network policy, UI theme (Auto / Dark / Light High-Contrast), keybindings, and copy-on-select |

### Session & Interface Commands

| Command | Alias | Purpose |
| --- | --- | --- |
| `/new` | — | Start a new session (retaining the active model, approval mode, and workspace) |
| `/agent` | — | Open the agent runtime configuration panel for main/sub-roles, tools (including max tool turns), decision acceleration, and sampling settings (switches back to Agent mode if run in Chat mode) |
| `/respond` | — | Open and resolve a pending tool approval or clarifying question |
| `/stop` | — | Stop the currently running task |
| `/copy` | — | Copy the latest assistant reply (use `/copy code [N]` to copy a specific code block) |
| `/clear` | — | Clear the terminal screen while preserving session history |
| `/language [code]` | — | View or switch the TUI display language |
| `/keys [reset]` | — | Customize keyboard shortcuts, or pass `reset` to restore defaults |
| `/help` (or `?`) | — | Display slash commands and keyboard shortcut reference |
| `/exit` | `/quit` | Exit the interactive terminal |

## Default Keyboard Shortcuts

All default keybindings can be customized in `/keys` (on some keyboard layouts, `Alt` maps to the `Option` key):

| Shortcut | Action |
| --- | --- |
| `Alt+M` | Open the model switcher |
| `Ctrl+N` | Open session history |
| `Ctrl+R` | Respond to a pending tool approval or question |
| `Ctrl+G` | Stop the active run |
| `Shift+Tab` | Toggle between **Ask Before Running** and **Auto-Approve** |
| `Ctrl+T` | Expand or collapse model thinking blocks |
| `Ctrl+Y` | Copy the latest assistant reply |
| `Alt+Enter` / `Ctrl+J` | Insert a newline in the input box |
| `Tab` | Move focus between the input box and bottom status controls |
| `Ctrl+L` | Redraw the terminal UI |
| `Ctrl+D` | Exit the interactive terminal |

## Model Switching and Management

- Press `Alt+M` or type `/model` to open the model picker, where entries are badged as **Local**, **LAN**, or **Online**.
- Type `/model local` to load, unload, tune context parameters, or unregister local models (unregistering a model never deletes the underlying file on disk).
- Type `/model lan` to manage LAN inference endpoints; select an entry and press `t` to probe connectivity and discover available models automatically. See [LAN Inference](./lan.md).
- Type `/model online` to add or update online API provider credentials.

## Dual Work Modes: Agent and Chat

The TUI provides two complementary work modes that you can switch between at any time via `/mode` while preserving unsent text, `@` references, and pasted draft blocks losslessly:

- **Agent Mode (default)**: Full tool calling, workspace file operations, OS terminal sandboxing, role delegation, and decision acceleration.
- **Chat Mode (`modx --chat` or `/mode chat`)**: Focused on lightweight streaming Q&A with a responsive stop button (`Ctrl+G`) and live history scrolling during generation, plus dedicated settings panels and history compaction:
  - **Inference & Advanced Sampling**: Configure temperature, max output tokens, Top-P, Top-K, Min-P, repeat penalty, presence penalty, frequency penalty, and seed for the current session or global defaults.
  - **System Prompt & Chat Templates**: Edit prompts, pick a template, save as template, or delete saved chat templates (shared with Desktop AI Chat).
  - **Knowledge Base & Retrieval Parameters**: Attach a knowledge base via `/link kb` or the bottom bar and tune retrieval method, top-K, and score threshold (external workspace mounting applies to Agent mode only).
  - **Compact History**: When a long conversation approaches high context usage, trigger **Compact History** directly from the panel to summarize older turns.

## Context Usage Indicator

A circular progress ring and percentage appear to the left of the model name in the bottom status bar (for example, `◔ 24% ● ModelName`), showing **used context percentage** in real time (consistent with CLI and desktop reporting). When usage approaches `100%`, start a fresh session with `/new`, run **Compact History** in Chat mode, or run `modx session compact <SESSION_ID>` from the shell. When the terminal narrows, the bottom bar collapses secondary elements across four responsive tiers.

## Mid-Run Message Send Modes

When you submit a new message while a task is actively running, behavior is controlled by **Send Mode** inside `/settings`:

- **Steer Immediately** (`steer`, default): Injects your supplementary instruction directly into the active run to refine scope or adjust direction on the fly.
- **Queue Messages** (`queue`): Places new messages into a pending queue and submits them sequentially after the current turn finishes.

Whenever queued messages are waiting, a queue bar appears above the input box allowing you to send immediately, pop back into the editor, or remove queued items.

## Handling Tool Approvals and Clarifying Questions

When a run triggers a sensitive operation requiring confirmation or asks a clarifying question, execution pauses and opens an interactive prompt (also accessible via `Ctrl+R` or `/respond`):

- **Clarifying Questions**: Select an option or enter a custom answer. If you prefer not to answer and want the agent to proceed using its own judgment, choose **Decline / Cancel**—the agent receives the skip signal and continues without stalling the session.
- **Tool Approvals**: Inspect the target file paths or shell command, then approve, approve once with network access, or reject the operation.

## Switching UI Languages

The TUI detects your terminal locale automatically and supports manual switching across five UI languages: English (`en-us` / `en`), Simplified Chinese (`zh-cn` / `zh`), Traditional Chinese (`zh-tw` / `tw`), Japanese (`ja-jp` / `ja`), and Korean (`ko-kr` / `ko`). Run `/language en` inside the TUI or `modx language en` from the shell.

## Scope Notes

- Adding, editing, or authorizing external MCP servers is performed through `modx mcp` subcommands.
- Creating new knowledge bases and chunking raw documents are performed in ModxAI Studio Desktop; the CLI can import pre-built knowledge-base indexes via `modx kb import` and attach them via `/link kb`.

## Related Documentation

- [ModxAI CLI Overview & Installation](./overview.md)
- [Command Reference](./commands.md)
- [LAN Inference](./lan.md)
- [Parallel Runs & Delegation](./delegation.md)
- [External Agent Integration](./external-agents.md)
- [Role Configuration](../agent/roles.md)
