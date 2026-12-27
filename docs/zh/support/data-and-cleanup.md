# 数据目录与卸载清理

> v1.2.2
> 2026-12

本文说明桌面端（ModxAI Studio）与命令行工具（ModxAI CLI）的默认数据存储位置、目录共享规则，以及卸载与彻底清理步骤。

## 桌面端（ModxAI Studio）

### 默认目录分布

| 数据类型 | 默认路径或说明 | 卸载应用时是否保留 |
|---------|----------------|------------------|
| 应用数据与本地数据库 | Windows：`%LOCALAPPDATA%\ModxAI`（即 `C:\Users\<用户名>\AppData\Local\ModxAI`）<br>macOS：`~/Library/Application Support/ModxAI`<br>Linux：`~/.local/share/ModxAI` | 保留 |
| 便携 Python 运行环境 | `<应用数据目录>/runtime`（可通过 `MODXAI_ENV_RUNTIME_DIR` 覆盖） | 保留 |
| 推理加速库 | `<应用数据目录>/libs` | 保留 |
| 本地模型文件 | 您在「模型中心」或安装向导中指定的目录 | 保留 |
| 生成图像与媒体文件 | 默认保存至应用临时目录，可在对应功能参数中另存至自定义位置 | 保留 |

> 便携 Python 运行环境空间要求：CPU 环境最低 10 GB（推荐 15 GB），GPU 环境最低 10 GB（推荐 20 GB）。详见[环境配置](../features/settings/environment.md#存储位置与空间要求)。

### 卸载与彻底清理

通过操作系统卸载 ModxAI Studio 只会移除主程序，不会自动删除本地数据库、运行环境和模型文件。如需彻底清理全部本地数据，请按顺序执行：

1. 先卸载 ModxAI Studio 主程序（若命令行工具仍在后台运行，请先执行 `modx daemon stop`）。
2. 手动删除上述 `ModxAI` 应用数据目录（包含本地数据库、配置、`runtime` 运行环境与 `libs` 加速库）。
3. 按需删除您自行指定的模型存放目录与导出数据目录。

> 清理应用数据目录前，请确认不再需要历史对话、智能体记忆、预设及本地知识库。

## 命令行工具（ModxAI CLI）

ModxAI CLI（`modx`）采用用户态目录隔离设计，无需系统管理员权限即可安装、更新与卸载。

### 默认目录分布

| 数据类型 | Windows | macOS | Linux | 覆盖方式 |
|---------|---------|-------|-------|---------|
| 程序安装目录 | `%USERPROFILE%\.modxai` | `~/.modxai` | `~/.modxai` | `-InstallDir` / `--install-dir` / `MODX_INSTALL_DIR` |
| 命令入口 | `%USERPROFILE%\.modxai\current\modx.exe` | `~/.local/bin/modx` | `~/.local/bin/modx` | `--bin-dir` / `MODX_BIN_DIR`（macOS / Linux） |
| CLI 会话、预设与凭据 | `%LOCALAPPDATA%\ModxAI-CLI` | `~/Library/Application Support/ModxAI-CLI` | `~/.local/share/ModxAI-CLI` | `--data-dir` |
| 引擎运行日志 | `<CLI 数据目录>\logs\engine.log` | `<CLI 数据目录>/logs/engine.log` | `<CLI 数据目录>/logs/engine.log` | 随 CLI 数据目录联动 |
| 共享 Python 运行环境 | `%LOCALAPPDATA%\ModxAI\runtime` | `~/Library/Application Support/ModxAI/runtime` | `~/.local/share/ModxAI/runtime` | `MODXAI_ENV_RUNTIME_DIR` |
| 共享推理加速库 | `%LOCALAPPDATA%\ModxAI\libs` | `~/Library/Application Support/ModxAI/libs` | `~/.local/share/ModxAI/libs` | 随共享环境目录联动 |

### CLI 与桌面端的数据关系

- **独立保存**：聊天会话、本地数据库、预设与 API 凭据各自独立存储（CLI 位于 `ModxAI-CLI`，桌面端位于 `ModxAI`），互不覆盖。
- **自动共享**：便携 Python 运行环境与底层推理加速库默认共用一份，避免重复下载数 GB 依赖。
- **本地模型复用**：磁盘上已有的 GGUF 模型无需复制，执行以下命令即可原地登记使用：

```sh
modx model register <模型路径>
```

### 卸载、修复与彻底清理

仅卸载 CLI 程序文件（默认保留本地会话、配置与模型）：

- **Windows（PowerShell）**：使用 `install.ps1` 传入 `-Uninstall` 参数执行卸载（例如 `.\install.ps1 -Uninstall`，详见[下载页面](https://www.modxai.net/zh/download)）。
- **macOS 与 Linux**：

  ```sh
  curl -fsSL https://releases.modxai.net/cli/install.sh | sh -s -- --uninstall
  ```

若安装文件损坏需要修复且保留现有数据，可运行：

```sh
modx update --recover-install --preserve-data
```

如需彻底清除 CLI 数据，在执行上述卸载命令后，手动删除对应系统的 `ModxAI-CLI` 数据目录；若本机未安装桌面端且不再需要共享运行环境，可一并删除同级目录下的 `ModxAI` 目录。

## 换机迁移与数据恢复

ModxAI 的本地数据库（包含对话记录、智能体记忆、运行预设与已保存凭据等）默认采用与当前设备环境绑定的本地加密保护。直接拷贝数据目录到新设备或重装操作系统后，若未提前配置恢复码，将无法直接解锁原数据库。

- **迁移前准备**：
  - **桌面端**：前往「设置 → 安全 → 数据恢复」点击 **立即生成**，离线保存 7 组恢复码（可导出 `.modxai-recovery.txt`），并通过 **核验备份** 确认无误。详见[安全设置](../features/settings/overview.md#安全设置)。
  - **CLI**：执行 `modx setup --generate-recovery-key` 生成并保存恢复码，再运行 `modx setup --verify-recovery-key` 核验。
- **双端独立管理**：桌面端（`ModxAI`）与命令行工具（`ModxAI-CLI`）的本地数据库各自独立加密；若两者均需迁移，请分别生成并保管各自的恢复码。
- **迁移后解锁**：将原数据目录迁移至目标设备的对应默认路径后，桌面端在锁定保护页输入恢复码点击 **解锁数据**，CLI 执行 `modx setup --unlock-recovery` 即可重新绑定当前设备。若遗失恢复码，桌面端提供的 **归档重建** 会完整保留原加密数据库备份文件，不会直接删除。

## 相关文档

- [故障排查](./troubleshooting.md)
- [常见问题](../faq.md)
- [环境配置](../features/settings/environment.md)
- [ModxAI CLI 概览与安装](../features/cli/overview.md)
