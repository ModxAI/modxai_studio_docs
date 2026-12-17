# Data Directories & Cleanup

> v1.2.2
> 2026-12

This guide explains where ModxAI Studio (Windows Desktop) and ModxAI CLI (macOS) store data, how directories are shared, and how to uninstall or perform a complete cleanup.

## Windows Desktop (ModxAI Studio)

### Default Storage Locations

| Data Category | Default Path or Behavior | Kept on Uninstall |
|---------------|--------------------------|-------------------|
| App data & local database | `C:\Users\<username>\AppData\Local\ModxAI` | Yes |
| Portable Python runtime | `C:\Users\<username>\AppData\Local\ModxAI\packages` | Yes |
| Local model files | The folder you selected in **Model Center** or setup | Yes |
| Generated images & media | System temp directory by default (customizable in parameters) | Yes |

> Portable Python runtime disk requirements: CPU runtime requires at least 10 GB (15 GB recommended); GPU runtime requires at least 10 GB (20 GB recommended). See [Environment Configuration](../features/settings/environment.md#storage-location-and-space-requirements).

### Uninstall and Full Cleanup

Uninstalling ModxAI Studio via Windows **Apps & Features** removes only the application binaries. Local databases, Python runtimes, and downloaded models remain on disk. To remove all local data:

1. Uninstall ModxAI Studio from Windows Settings.
2. Delete the application data folder: `C:\Users\<username>\AppData\Local\ModxAI` (this removes the local database, settings, and the `packages` runtime folder).
3. Delete your custom model storage and exported dataset folders.

> Back up any chat history, agent memories, presets, or local knowledge bases you still need before deleting the application data directory.

## macOS CLI (ModxAI CLI)

ModxAI CLI (`modx`) in v1.2.2 supports Apple Silicon (M-series Macs) and isolates user-space data cleanly.

### Default Storage Locations

| Data Category | Default Path | Override Flag / Env Var |
|---------------|--------------|-------------------------|
| Program installation | `~/.modxai` | `--install-dir` / `MODX_INSTALL_DIR` |
| Command binary | `~/.local/bin/modx` | `--bin-dir` / `MODX_BIN_DIR` |
| CLI sessions, presets & credentials | `~/Library/Application Support/ModxAI-CLI` | `--data-dir` / `MODXAI_USER_DATA_DIR` |
| Engine runtime log | `<CLI data dir>/logs/engine.log` | Follows CLI data directory |
| Shared Python runtime | `~/Library/Application Support/ModxAI/runtime` | `MODXAI_ENV_RUNTIME_DIR` |
| Shared acceleration libraries | `~/Library/Application Support/ModxAI/libs` | Shared path |

### Data Sharing Between CLI and Desktop

- **Isolated state**: Chat sessions, local databases, presets, and API credentials are stored separately so CLI runs never overwrite desktop data.
- **Shared runtime**: The managed Python runtime and inference acceleration libraries are shared automatically to avoid multi-gigabyte duplicate downloads.
- **In-place model reuse**: Register existing local GGUF files without copying them:

```sh
modx model register <model_path>
```

### Uninstall, Repair, and Full Cleanup

Remove CLI program files while keeping local sessions, settings, and models:

```sh
curl -fsSL https://releases.modxai.net/cli/install.sh | sh -s -- --uninstall
```

Repair a broken CLI installation while preserving user data:

```sh
modx update --recover-install --preserve-data
```

To completely clear CLI data after uninstalling, delete `~/Library/Application Support/ModxAI-CLI`. If you do not use the desktop app and no longer need the shared runtime, delete `~/Library/Application Support/ModxAI` as well.

## Related Guides

- [Troubleshooting](./troubleshooting.md)
- [FAQ](../faq.md)
- [Environment Configuration](../features/settings/environment.md)
- [ModxAI CLI Overview](../features/cli/overview.md)
