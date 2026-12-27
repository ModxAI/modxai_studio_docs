# ModxAI CLI Overview & Installation

> v1.2.2
> 2026-12

ModxAI CLI (`modx`) is ModxAI's standalone command-line tool. Developers can chat, switch models, and manage workspaces directly in the interactive terminal UI (TUI), or invoke local models, offline knowledge bases, data processing, fine-tuning, recursive self-improvement (RSI), scheduled tasks, and decision models from automation scripts and external agents.

`modx` shares the same core agent runtime as the ModxAI Studio desktop app, pairing a dual-mode interactive terminal UI (`modx` / `modx --chat`) with command-line and automation interfaces via `modx chat`, `modx exec`, `modx service`, `modx rpc`, and `modx mcp-serve`.

## Installation

`modx` runs independently—you do not need to install the desktop app first or create a manual Python virtual environment. Builds are provided for Windows (x64), macOS (Apple Silicon), and Linux (`x86_64` and `ARM64`); you can also check the latest installation commands on the official [download page](https://www.modxai.net/en/download).

### Windows (PowerShell)

On Windows 10/11 (64-bit, installing to an NTFS volume), open PowerShell and run the PowerShell install command from the [download page](https://www.modxai.net/en/download) (or download `install.ps1` and run `.\install.ps1` locally).

The installer automatically adds `%USERPROFILE%\.modxai\current` to your user `Path` environment variable. Reopen your terminal window and run `modx --version` to verify.

### macOS & Linux

The macOS (Apple Silicon) and Linux (`x86_64` / `aarch64`) installer requires system `python3`. Run the following command in your terminal to install the latest stable release:

```sh
curl -fsSL https://releases.modxai.net/cli/install.sh | sh
```

The installer does not modify your shell configuration automatically. The executable is placed at `~/.local/bin/modx`; if your terminal reports that `modx` is not found, add `~/.local/bin` to your shell `PATH` (using `~/.zshrc` as an example; Bash users can use `~/.bashrc`):

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
modx --version
```

## Default Directory Layout

| Purpose | Windows Default | macOS Default | Linux Default | Override Option |
| --- | --- | --- | --- | --- |
| Package installation | `%USERPROFILE%\.modxai` | `~/.modxai` | `~/.modxai` | Installer flag `-InstallDir` / `--install-dir` or `MODX_INSTALL_DIR` |
| Executable entrypoint | `%USERPROFILE%\.modxai\current\modx.exe` | `~/.local/bin/modx` | `~/.local/bin/modx` | Installer flag `--bin-dir` or `MODX_BIN_DIR` (macOS / Linux) |
| CLI user data & config | `%LOCALAPPDATA%\ModxAI-CLI` | `~/Library/Application Support/ModxAI-CLI` | `~/.local/share/ModxAI-CLI` | `--data-dir` |
| Background engine log | `<CLI Data Dir>\logs\engine.log` | `<CLI Data Dir>/logs/engine.log` | `<CLI Data Dir>/logs/engine.log` | Follows CLI data directory |
| Shared Python runtime | `%LOCALAPPDATA%\ModxAI\runtime` | `~/Library/Application Support/ModxAI/runtime` | `~/.local/share/ModxAI/runtime` | `MODXAI_ENV_RUNTIME_DIR` |
| Shared inference libraries | `%LOCALAPPDATA%\ModxAI\libs` | `~/Library/Application Support/ModxAI/libs` | `~/.local/share/ModxAI/libs` | Follows shared runtime root |

## Data Isolation vs. Shared Runtime with ModxAI Studio Desktop

When both the desktop app and the CLI are used on the same machine, they isolate mutable user state while sharing heavy runtime dependencies:

- **Isolated Sessions and Configs**: Session history, local databases, presets, API credentials, and model registries are stored separately (`ModxAI-CLI` vs. `ModxAI`), preventing state from overwriting each other.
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

   - **Local GGUF Models**: Install the local inference runtime for your hardware and register your local GGUF file:

     ```sh
     modx setup --install-runtime
     modx setup --local-model /path/to/model.gguf
     ```

   - **LAN Models**: Launch `modx`, enter `/model lan`, add the LAN host's inference endpoint, and probe connectivity. See [LAN Inference](./lan.md).

3. **Optional Extended Python Environment**: If you need web browsing, source code analysis, speech synthesis, or training data pipelines, install the corresponding component (`all`, `agent`, `tts`, or `code`; Linux also supports `vllm`; add `--mirror ALIYUN` or `--mirror TENCENT` in Mainland China):

   ```sh
   modx setup --install-env agent
   ```

   When notified of runtime dependency updates after a version upgrade, run `modx setup --upgrade-env` to update packages and clean up legacy dependencies.

Once initialized, run `modx` (or `modx --chat`) to open the interactive terminal UI, `modx chat "Question"` for direct chat, or `modx exec "Your task"` for a one-shot agent run.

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

- **Windows (PowerShell)**: Run `install.ps1` with `-Uninstall` (see the uninstall instructions on the [download page](https://www.modxai.net/en/download), or run `.\install.ps1 -Uninstall` locally).
- **macOS & Linux**: Re-run the installer script with `--uninstall`:

  ```sh
  curl -fsSL https://releases.modxai.net/cli/install.sh | sh -s -- --uninstall
  ```

Uninstalling stops the background engine, cleans up program version directories, and removes installer-added environment paths or entrypoints while **preserving** your sessions, settings, and credentials in `ModxAI-CLI` by default; see [Data Directories & Cleanup](../../support/data-and-cleanup.md) for complete removal steps.

## Troubleshooting

- **`command not found: modx`**: On macOS or Linux, verify that `~/.local/bin` is in your shell `PATH`; on Windows, open a new PowerShell window so the updated user `Path` takes effect.
- **`modx exec` exits immediately with code `2`**: In most cases the user license has not yet been accepted on a fresh install—run `modx setup --accept-license` once.
- **How do I enable hardware acceleration for local models?**: Running `modx setup --install-runtime` automatically matches the available hardware acceleration backend for your machine (such as CUDA, Metal, or Vulkan/CPU). GPU layers are assigned automatically when loading a model and can be adjusted in model settings if needed.

## Related Documentation

- [Interactive Terminal (TUI)](./tui.md)
- [Command Reference](./commands.md)
- [External Agent Integration](./external-agents.md)
- [Parallel Runs & Delegation](./delegation.md)
- [LAN Inference](./lan.md)
- [Use Studio Features from an Agent](../agent/app-services.md)
