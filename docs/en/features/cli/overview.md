# ModxAI CLI Overview & Installation

> v1.2.2
> 2026-12

ModxAI CLI (`modx`) is ModxAI's standalone command-line tool. Developers can chat, switch models, and manage workspaces directly in the interactive terminal UI (TUI), or invoke local models, offline knowledge bases, data processing, fine-tuning, recursive self-improvement (RSI), scheduled tasks, and decision models from automation scripts and external agents.

`modx` shares the same core agent runtime as the ModxAI Studio desktop app, pairing an interactive terminal experience with programmatic interfaces via `modx exec`, `modx service`, `modx rpc`, and `modx mcp-serve`.

## Supported Platforms

| Platform | 1.2.2 Status |
| --- | --- |
| macOS (Apple Silicon / M-series chips; Intel Macs are not supported) | Available |
| Linux ARM64 | Coming soon |
| Windows | Coming soon |

## Installation

`modx` runs independently—you do not need to install the desktop app first or create a manual Python virtual environment (the installer only requires macOS system `python3`).

Run the following command in your Mac (M-series) terminal to install the latest stable release:

```sh
curl -fsSL https://releases.modxai.net/cli/install.sh | sh
```

### Adding `modx` to `PATH`

The installer does not modify your shell configuration automatically. After installation, the executable is placed at `~/.local/bin/modx`. If your terminal reports that `modx` is not found, add `~/.local/bin` to your `PATH`:

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
modx --version
```

## Default Directory Layout

| Purpose | Default Path (macOS) | Override Option |
| --- | --- | --- |
| Package installation | `~/.modxai` | Installer flag `--install-dir` or `MODX_INSTALL_DIR` |
| Executable entrypoint | `~/.local/bin/modx` | Installer flag `--bin-dir` or `MODX_BIN_DIR` |
| CLI user data & config | `~/Library/Application Support/ModxAI-CLI` | `--data-dir` or `MODXAI_USER_DATA_DIR` |
| Background engine log | `<CLI Data Dir>/logs/engine.log` | Follows CLI data directory |
| Shared Python runtime | `~/Library/Application Support/ModxAI/runtime` | `MODXAI_ENV_RUNTIME_DIR` |
| Shared inference libraries | `~/Library/Application Support/ModxAI/libs` | Follows shared runtime root |

## Data Isolation vs. Shared Runtime with ModxAI Studio Desktop

When both the desktop app and the CLI are used on the same machine, they isolate mutable user state while sharing heavy runtime dependencies:

- **Isolated Sessions and Configs**: Session history, local databases, presets, API credentials, and model registries are stored separately (`ModxAI-CLI` vs. `ModxAI`), preventing CLI scripts from overwriting desktop state.
- **Shared Runtime Dependencies**: The managed Python environment and hardware-accelerated inference libraries (`llama.cpp`, etc.) are shared automatically to avoid multi-gigabyte duplicate downloads.
- **In-Place Local Model Registration**: Existing GGUF model files on disk can be registered read-only in place via `modx model register` without copying files or consuming extra disk space:

```sh
modx model register /path/to/your-model.gguf
```

## First-Run Initialization

Before running tasks for the first time, accept the user license and connect at least one model source:

1. **Accept the User License**: Run `modx` interactively and confirm at the prompt, or accept non-interactively in automated setups:

   ```sh
   modx setup --accept-license
   ```

2. **Connect a Model** (choose one or configure all three):

   - **Online API Models**: Run `modx setup` without arguments to launch the interactive wizard, select a provider, enter your API key, and choose a default model. Credentials are encrypted in the local credential store rather than left in shell history (run `modx setup --list` to inspect configured models and presets):

     ```sh
     modx setup
     ```

   - **Local GGUF Models**: Install the local inference runtime (Metal acceleration is enabled automatically on M-series Macs) and register your local GGUF file:

     ```sh
     modx setup --install-runtime
     modx setup --local-model /path/to/model.gguf
     ```

   - **LAN Models**: Launch `modx`, enter `/model lan`, add the LAN host's inference endpoint, and probe connectivity. See [LAN Inference](./lan.md).

3. **Optional Extended Python Environment**: If you need web browsing, source code analysis, speech synthesis, or training data pipelines, install the corresponding component (`all`, `agent`, `tts`, `vllm`, or `code`; add `--mirror ALIYUN` or `--mirror TENCENT` in Mainland China):

   ```sh
   modx setup --install-env agent
   ```

   When notified of runtime dependency updates after a version upgrade, run `modx setup --upgrade-env` to update packages and clean up legacy dependencies.

Once initialized, run `modx` to open the interactive terminal UI, or run `modx exec "Your task"` for a one-shot non-interactive execution.

## Upgrading, Rolling Back, and Uninstalling

### Check and Upgrade

```sh
# Check whether a newer version is available without modifying local files
modx update --check

# Download and upgrade to the latest stable version
modx update
```

### Rollback and Installation Recovery

To roll back to the previously installed version:

```sh
modx update --rollback
```

Append `--offline` in air-gapped environments (rollbacks below the minimum security baseline are blocked automatically). If an interrupted network connection leaves an incomplete upgrade, run `modx update --recover-install --preserve-data` to repair program files without affecting user data.

### Uninstall

Re-run the official installer script with `--uninstall`:

```sh
curl -fsSL https://releases.modxai.net/cli/install.sh | sh -s -- --uninstall
```

Uninstalling stops the background engine and removes program binaries while **preserving** your sessions, settings, and credentials in `~/Library/Application Support/ModxAI-CLI` by default; delete that folder manually if you want a complete wipe.

## Troubleshooting

- **`command not found: modx`**: Verify that `~/.local/bin` has been added to `PATH` in your shell config, or test `~/.local/bin/modx --version` directly.
- **`modx exec` exits immediately with code `2`**: In most cases the user license has not yet been accepted on a fresh install—run `modx setup --accept-license` once.
- **Do I need to configure GPU layer counts manually on Mac?**: No. Mac (M-series) automatically uses unified memory and Metal hardware acceleration without manual GPU layer tuning.

## Related Documentation

- [Interactive Terminal (TUI)](./tui.md)
- [Command Reference](./commands.md)
- [External Agent Integration](./external-agents.md)
- [Parallel Runs & Delegation](./delegation.md)
- [LAN Inference](./lan.md)
- [Use Studio Features from an Agent](../agent/app-services.md)
