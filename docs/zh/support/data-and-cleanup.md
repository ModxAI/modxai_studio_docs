# 数据目录与卸载清理

> v1.2.2
> 2026-12

本文说明 ModxAI Studio（Windows 桌面版）与 ModxAI CLI（macOS 命令行版）的默认数据存储位置、目录共享规则以及卸载与彻底清理步骤。

## Windows 桌面版（ModxAI Studio）

### 默认目录分布

| 数据类型 | 默认路径或说明 | 卸载应用时是否保留 |
|---------|----------------|------------------|
| 应用数据与本地数据库 | `C:\Users\<用户名>\AppData\Local\ModxAI` | 保留 |
| 便携 Python 运行环境 | `C:\Users\<用户名>\AppData\Local\ModxAI\packages` | 保留 |
| 本地模型文件 | 您在「模型中心」或安装向导中指定的目录 | 保留 |
| 生成图像与媒体文件 | 默认保存至系统临时目录，可在参数中自定义保存位置 | 保留 |

> 便携 Python 运行环境空间要求：CPU 环境最低 10 GB（推荐 15 GB），GPU 环境最低 10 GB（推荐 20 GB）。详见[环境配置](../features/settings/environment.md#存储位置与空间要求)。

### 卸载与彻底清理

通过 Windows 系统「应用与功能」卸载 ModxAI Studio 只会移除主程序，不会删除本地数据库、运行环境和模型文件。如需彻底清理所有数据，请按顺序手动删除：

1. 先卸载 ModxAI Studio 主程序。
2. 删除应用数据目录：`C:\Users\<用户名>\AppData\Local\ModxAI`（包含本地数据库、配置及 `packages` 运行环境）。
3. 删除您自定义的模型文件目录与导出数据目录。

> 清理应用数据目录前，请确认不再需要历史对话、智能体记忆、预设及本地知识库。

## macOS 命令行版（ModxAI CLI）

ModxAI CLI（`modx`）在 v1.2.2 面向 Apple Silicon（M 系列芯片）提供，采用用户态目录隔离设计。

### 默认目录分布

| 数据类型 | 默认路径 | 覆盖方式 |
|---------|---------|---------|
| 程序安装目录 | `~/.modxai` | `--install-dir` / `MODX_INSTALL_DIR` |
| 命令入口 | `~/.local/bin/modx` | `--bin-dir` / `MODX_BIN_DIR` |
| CLI 会话、预设与凭据 | `~/Library/Application Support/ModxAI-CLI` | `--data-dir` / `MODXAI_USER_DATA_DIR` |
| 引擎运行日志 | `<CLI 数据目录>/logs/engine.log` | 随 CLI 数据目录变化 |
| 共享 Python 运行环境 | `~/Library/Application Support/ModxAI/runtime` | `MODXAI_ENV_RUNTIME_DIR` |
| 共享推理加速库 | `~/Library/Application Support/ModxAI/libs` | 固定共享路径 |

### CLI 与桌面版的数据关系

- **独立保存**：聊天会话、本地数据库、预设与 API 凭据各自独立存储，互不覆盖。
- **自动共享**：Python 运行环境与底层推理加速库默认共用一份，避免重复下载数 GB 依赖。
- **本地模型复用**：磁盘上已有的 GGUF 模型无需复制，执行以下命令即可原地登记使用：

```sh
modx model register <模型路径>
```

### 卸载、修复与彻底清理

仅卸载 CLI 程序文件（保留本地会话、配置与模型）：

```sh
curl -fsSL https://releases.modxai.net/cli/install.sh | sh -s -- --uninstall
```

若安装文件损坏需要修复且保留现有数据，可运行：

```sh
modx update --recover-install --preserve-data
```

如需彻底清除 CLI 数据，在执行上述卸载命令后，手动删除 `~/Library/Application Support/ModxAI-CLI`；若本机未保留桌面版且不再需要运行环境，再一并删除 `~/Library/Application Support/ModxAI`。

## 相关文档

- [故障排查](./troubleshooting.md)
- [常见问题](../faq.md)
- [环境配置](../features/settings/environment.md)
- [ModxAI CLI 概览](../features/cli/overview.md)
