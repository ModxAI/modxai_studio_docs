# Data Directories & Cleanup

> v1.2.2
> 2026-12

This guide explains where the desktop app (ModxAI Studio) and the command-line tool (ModxAI CLI) store data, how directories are shared, and how to uninstall or perform a complete cleanup.

## Desktop App (ModxAI Studio)

### Default Storage Locations

| Data Category | Default Path or Behavior | Kept on Uninstall |
|---------------|--------------------------|-------------------|
| App data & local database | Windows: `%LOCALAPPDATA%\ModxAI` (`C:\Users\<username>\AppData\Local\ModxAI`)<br>macOS: `~/Library/Application Support/ModxAI`<br>Linux: `~/.local/share/ModxAI` | Yes |
| Portable Python runtime | `<App data dir>/runtime` (override via `MODXAI_ENV_RUNTIME_DIR`) | Yes |
| Inference acceleration libraries | `<App data dir>/libs` | Yes |
| Local model files | The folder you selected in **Model Center** or setup | Yes |
| Generated images & media | App temp directory by default (can be saved to a custom location in feature settings) | Yes |

> Portable Python runtime disk requirements: CPU runtime requires at least 10 GB (15 GB recommended); GPU runtime requires at least 10 GB (20 GB recommended). See [Environment Configuration](../features/settings/environment.md#storage-location-and-space-requirements).

### Uninstall and Full Cleanup

Uninstalling ModxAI Studio through your operating system removes only the application binaries. Local databases, Python runtimes, and downloaded models remain on disk. To remove all local data:

1. Uninstall ModxAI Studio (if ModxAI CLI is running in the background, run `modx daemon stop` first).
2. Manually delete the `ModxAI` application data directory listed above (this removes the local database, settings, `runtime`, and `libs`).
3. Delete your custom model storage and exported dataset folders as needed.

> Back up any chat history, agent memories, presets, or local knowledge bases you still need before deleting the application data directory.

## Command-Line Tool (ModxAI CLI)

ModxAI CLI (`modx`) uses user-space directory isolation and can be installed, updated, and uninstalled without administrator privileges.

### Default Storage Locations

| Data Category | Windows | macOS | Linux | Override Flag / Env Var |
|---------------|---------|-------|-------|-------------------------|
| Program installation | `%USERPROFILE%\.modxai` | `~/.modxai` | `~/.modxai` | `-InstallDir` / `--install-dir` / `MODX_INSTALL_DIR` |
| Command binary | `%USERPROFILE%\.modxai\current\modx.exe` | `~/.local/bin/modx` | `~/.local/bin/modx` | `--bin-dir` / `MODX_BIN_DIR` (macOS / Linux) |
| CLI sessions, presets & credentials | `%LOCALAPPDATA%\ModxAI-CLI` | `~/Library/Application Support/ModxAI-CLI` | `~/.local/share/ModxAI-CLI` | `--data-dir` |
| Engine runtime log | `<CLI data dir>\logs\engine.log` | `<CLI data dir>/logs/engine.log` | `<CLI data dir>/logs/engine.log` | Follows CLI data directory |
| Shared Python runtime | `%LOCALAPPDATA%\ModxAI\runtime` | `~/Library/Application Support/ModxAI/runtime` | `~/.local/share/ModxAI/runtime` | `MODXAI_ENV_RUNTIME_DIR` |
| Shared acceleration libraries | `%LOCALAPPDATA%\ModxAI\libs` | `~/Library/Application Support/ModxAI/libs` | `~/.local/share/ModxAI/libs` | Follows shared runtime directory |

### Data Sharing Between CLI and Desktop

- **Isolated state**: Chat sessions, local databases, presets, and API credentials are stored separately (`ModxAI-CLI` for CLI, `ModxAI` for desktop) so they never overwrite each other.
- **Shared runtime**: The managed Python runtime and inference acceleration libraries are shared automatically to avoid multi-gigabyte duplicate downloads.
- **In-place model reuse**: Register existing local GGUF files without copying them:

```sh
modx model register <model_path>
```

### Uninstall, Repair, and Full Cleanup

Remove CLI program files while keeping local sessions, settings, and models:

- **Windows (PowerShell)**: Run `install.ps1` with `-Uninstall` (for example `.\install.ps1 -Uninstall`; see the [download page](https://www.modxai.net/en/download)).
- **macOS & Linux**:

  ```sh
  curl -fsSL https://releases.modxai.net/cli/install.sh | sh -s -- --uninstall
  ```

Repair a broken CLI installation while preserving user data:

```sh
modx update --recover-install --preserve-data
```

To completely clear CLI data after uninstalling, manually delete the `ModxAI-CLI` directory for your OS. If you do not use the desktop app and no longer need the shared runtime, delete the sibling `ModxAI` directory as well.

## Device Migration & Data Recovery

ModxAI encrypts local databases (chats, agent memories, presets, and saved credentials) and binds them to the current device environment by default. Copying the data directory to a new machine or reinstalling the OS without a recovery key configured beforehand prevents unlocking the original database.

- **Before migrating**:
  - **Desktop**: Open **Settings → Security → Data Recovery**, click **Generate Now**, store the 7-group recovery key offline (you can export `.modxai-recovery.txt`), and confirm it with **Verify Backup**. See [Security Settings](../features/settings/overview.md#security-settings).
  - **CLI**: Run `modx setup --generate-recovery-key` to generate and save your recovery key, then run `modx setup --verify-recovery-key` to verify it.
- **Independent databases**: Desktop (`ModxAI`) and CLI (`ModxAI-CLI`) encrypt their local databases separately. If you migrate both, generate and save a recovery key for each.
- **Unlocking after migration**: Copy the original data directory to the target default path on the new machine. On desktop, enter the recovery key on the locked screen and click **Unlock Data**; on CLI, run `modx setup --unlock-recovery` to rebind to the current device. If the recovery key is lost, the desktop **Archive & Reset** option preserves the original encrypted database as an archived backup rather than deleting it.

## Related Guides

- [Troubleshooting](./troubleshooting.md)
- [FAQ](../faq.md)
- [Environment Configuration](../features/settings/environment.md)
- [ModxAI CLI Overview & Installation](../features/cli/overview.md)
