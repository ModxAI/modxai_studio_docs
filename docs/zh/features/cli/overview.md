# ModxAI CLI 概览与安装

> v1.2.2
> 2026-12

ModxAI CLI（命令名 `modx`）是 ModxAI 的独立命令行工具。开发者既可以在终端交互界面（TUI）中直接对话、切换模型和管理工作区，也可以在自动化脚本或外部智能体中调用本机模型、离线知识库，以及数据处理、模型微调、自我改进（RSI）、定时任务与决策模型等应用内功能。

`modx` 与桌面端 ModxAI Studio 共用同一套智能体执行内核，同时提供面向人工交互的终端界面与面向自动化集成的 `modx exec`、`modx service`、`modx rpc` 及 `modx mcp-serve` 接口。

## 支持平台

| 平台 | 1.2.2 支持状态 |
| --- | --- |
| macOS（Apple Silicon，M 系列芯片；暂不支持 Intel Mac） | 正式支持 |
| Linux ARM64 | 即将推出 |
| Windows | 即将推出 |

## 安装

`modx` 为独立运行的命令行程序，无需预先安装桌面客户端，也无需手动创建 Python 虚拟环境（安装脚本仅依赖系统自带的 `python3`）。

在 Mac（M 系列芯片）终端执行以下命令安装最新稳定版：

```sh
curl -fsSL https://releases.modxai.net/cli/install.sh | sh
```

### 将命令加入 PATH

安装脚本不会自动修改用户的 shell 配置文件。安装完成后可执行文件位于 `~/.local/bin/modx`；若终端提示未找到 `modx`，请将 `~/.local/bin` 加入 `PATH`：

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
modx --version
```

## 默认目录说明

| 用途 | 默认路径（macOS） | 自定义覆盖方式 |
| --- | --- | --- |
| 程序安装目录 | `~/.modxai` | 安装参数 `--install-dir` 或环境变量 `MODX_INSTALL_DIR` |
| 命令入口 | `~/.local/bin/modx` | 安装参数 `--bin-dir` 或环境变量 `MODX_BIN_DIR` |
| CLI 数据与配置 | `~/Library/Application Support/ModxAI-CLI` | `--data-dir` 或环境变量 `MODXAI_USER_DATA_DIR` |
| 后台引擎日志 | `<CLI 数据目录>/logs/engine.log` | 随 CLI 数据目录联动 |
| 共享 Python 环境 | `~/Library/Application Support/ModxAI/runtime` | 环境变量 `MODXAI_ENV_RUNTIME_DIR` |
| 共享推理加速库 | `~/Library/Application Support/ModxAI/libs` | 随共享环境目录联动 |

## 与桌面端 ModxAI Studio 的数据划分

在同一台设备上同时使用桌面端与 CLI 时，两者遵循“会话与配置隔离、运行库共享”的划分原则：

- **会话与配置相互独立**：会话历史、本地数据库、运行预设、API 凭据及模型登记表各自独立存储（CLI 位于 `ModxAI-CLI`，桌面端位于 `ModxAI`），避免状态互相覆盖。
- **运行依赖默认共享**：内置 Python 运行环境与 `llama.cpp` 等推理加速库默认共用同一路径，避免重复下载数 GB 依赖。
- **原地复用本地模型文件**：本机已有的 GGUF 模型文件可通过 `modx model register` 以只读方式登记路径，不会复制原文件或额外占用磁盘空间：

```sh
modx model register /path/to/your-model.gguf
```

## 首次运行配置

首次使用前需完成许可确认并接入至少一个模型：

1. **确认用户许可**：直接运行 `modx` 按界面提示确认；在自动化环境中可通过以下命令非交互完成：

   ```sh
   modx setup --accept-license
   ```

2. **连接模型**（三种来源任选其一，也可同时配置）：

   - **在线模型**：运行不带参数的 `modx setup` 启动配置向导，选择服务商、填入 API Key 并选定默认模型。密钥将加密保存在本地凭据库中，不会留存于终端命令历史（可通过 `modx setup --list` 查看当前已配置的模型与预设）：

     ```sh
     modx setup
     ```

   - **本地 GGUF 模型**：先安装本地推理运行库（M 系列芯片自动启用 Metal 加速），随后登记模型路径：

     ```sh
     modx setup --install-runtime
     modx setup --local-model /path/to/model.gguf
     ```

   - **局域网模型**：运行 `modx` 进入交互终端，输入 `/model lan` 添加局域网主机的推理地址并探测连通性，详见[局域网推理](./lan.md)。

3. **按需安装扩展 Python 环境**：若需使用联网浏览检索、代码分析、语音合成或训练数据处理等扩展能力，可按组件安装（可选 `all`、`agent`、`tts`、`vllm`、`code`；国内网络环境可追加 `--mirror ALIYUN` 或 `--mirror TENCENT`）：

   ```sh
   modx setup --install-env agent
   ```

   后续收到运行环境更新提示时，执行 `modx setup --upgrade-env` 即可完成依赖升级与旧包清理。

初始化完成后，运行 `modx` 即可进入交互终端，或使用 `modx exec "任务描述"` 直接执行单次非交互任务。

## 升级、回退与卸载

### 检查与升级

```sh
# 仅检查是否有可用新版本，不修改本地文件
modx update --check

# 下载并升级至最新稳定版
modx update
```

### 版本回退与安装修复

如需回退至上一已安装版本：

```sh
modx update --rollback
```

离线环境下可追加 `--offline`（若历史版本低于最低安全版本基线，系统将提示并拒绝回退）。若升级过程中因网络中断导致安装不完整，可执行 `modx update --recover-install --preserve-data` 修复程序文件，已有用户数据不受影响。

### 卸载

重新执行安装脚本并传入 `--uninstall` 参数：

```sh
curl -fsSL https://releases.modxai.net/cli/install.sh | sh -s -- --uninstall
```

卸载操作会停止后台引擎并移除程序目录，默认**保留** `~/Library/Application Support/ModxAI-CLI` 中的会话、配置与凭据；如需彻底清除，手动删除该目录即可。

## 常见问题

- **执行 `modx` 提示 `command not found`**：请确认 `~/.local/bin` 已写入 shell `PATH`，或先运行 `~/.local/bin/modx --version` 验证安装路径。
- **脚本调用 `modx exec` 退出并返回退出码 `2`**：常见原因为首次安装后尚未确认用户许可，请先执行一次 `modx setup --accept-license`。
- **加载本地模型是否需要手动设置 GPU 层数**：Mac（M 系列芯片）会自动启用统一内存与 Metal 硬件加速，无需手动指定 GPU 层数。

## 相关文档

- [交互终端（TUI）](./tui.md)
- [命令参考](./commands.md)
- [外部智能体调用](./external-agents.md)
- [并行与角色委派](./delegation.md)
- [局域网推理](./lan.md)
- [让智能体操作应用功能](../agent/app-services.md)
