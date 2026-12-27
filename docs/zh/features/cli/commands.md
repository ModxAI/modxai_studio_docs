# 命令参考

> v1.2.2
> 2026-12

本页汇总 ModxAI CLI（`modx`）的全局通用参数、退出码契约以及全部顶层子命令。如需查看任意命令的完整选项说明，可在终端执行 `modx <命令> --help` 或 `modx <命令> <子命令> --help`。

## 通用参数

绝大多数子命令均支持以下通用选项：

| 参数 | 说明 |
| --- | --- |
| `--json` | 以标准 JSON 格式输出结果，便于脚本与程序解析 |
| `--verbose` | 输出详细的调试与执行诊断信息 |
| `--data-dir DIR` | 指定 `ModxAI-CLI` 数据目录，覆盖默认存储路径 |
| `--version` | 显示当前 `modx` 版本号 |
| `-h`, `--help` | 查看当前命令的参数帮助说明 |

## 退出码

自动化脚本与外部智能体可根据进程退出码判断执行状态：

| 退出码 | 状态说明 |
| :---: | --- |
| `0` | 执行成功 |
| `1` | 常规执行失败 |
| `2` | 参数用法错误、传入了互斥选项，或缺少前置初始化（如尚未确认用户许可） |
| `3` | 权限不足，或访问路径超出了授权的工作区范围 |
| `4` | 本地后台引擎、服务或指定模型当前不可用 |
| `5` | 等待超时（如超过 `--timeout` 设定的等待时限） |
| `6` | 任务已暂停，正在等待人工审批操作或回应提问 |
| `130` | 被中断信号终止（如按下 `Ctrl+C`）或输出管道已关闭 |

## 顶层命令速览

| 命令 | 用途 |
| --- | --- |
| `chat` | 直接执行单轮或会话内模型对话（支持知识库检索、提示词模板、附件与流式输出） |
| `exec` | 提交单次智能体任务并等待结果（追加 `--detach` 可转为后台异步执行） |
| `run` | 查询、中止、补充指令、回应审批/提问、读取结果文件或统一等待多个任务 |
| `session` | 创建、查询、压缩、归档与批量清理本地会话 |
| `model` | 登记、探测、加载或卸载本地模型，查看局域网与在线模型 |
| `preset` | 查看、创建、编辑、导入或导出智能体运行预设 |
| `service` | 列出并直接调用数据处理、训练、RSI、定时任务、决策模型等应用内功能 |
| `setup` | 初始化许可确认、模型连接、凭据与 Python 运行环境 |
| `daemon` | 启动、查询或停止本机后台常驻引擎 |
| `logs` | 查看或实时追踪引擎与任务运行日志 |
| `update` | 检查更新、升级版本、回退旧版或修复安装 |
| `rpc` | 通过标准输入输出（stdio）启动 JSON-RPC 2.0 服务 |
| `mcp-serve` | 通过 MCP stdio 协议向外部智能体客户端开放本地能力 |
| `kb` | 查看、导入或移除本地知识库登记 |
| `skill` | 列出并查看本地 Skills 详情 |
| `tool` | 查看内置工具分组及所需运行环境状态 |
| `mcp` | 添加、测试、授权或启停外部 MCP 服务 |
| `language` | 查看或切换终端界面语言 |

## `chat`：直接执行模型对话

不启动智能体工具循环，直接向本地、局域网或在线模型发送对话请求（传入 `-` 表示从标准输入读取），也可使用 `--prompt-file FILE` 读取文件（若希望进入交互式对话界面，请运行 `modx --chat`）。

| 常用参数 | 说明 |
| --- | --- |
| `--session SESSION_ID` / `--ephemeral` | 在指定对话会话中续聊，或使用不留存列表记录的临时会话（二选一） |
| `--model NAME_OR_REF` / `--backend {auto,local,lan,online}` / `--credential ID` | 指定模型、后端来源或已保存的在线/局域网凭据 ID |
| `--attach PATH` | 附加工作区内的文件或媒体附件（可重复传入） |
| `--system-prompt TEXT` / `--template-id ID` | 覆盖单轮系统提示词，或套用已保存的对话提示词模板 |
| `--kb COLLECTION` / `--no-kb` | 指定本次对话挂载的本地知识库，或显式关闭知识库检索 |
| `--retrieval-method` / `--rag-topk` / `--rag-score-threshold` / `--max-context-length` | 按单次调用覆盖知识库检索方式与召回参数 |
| `--output-format {text,json,stream-json}` / `-o PATH` | 输出纯文本、完整 JSON 或 JSONL 流式事件，或将完整回复写入文件 |
| `--temperature` / `--max-tokens` / `--top-p` / `--top-k` / `--min-p` / `--repeat-penalty` / `--presence-penalty` / `--frequency-penalty` / `--seed` / `--thinking` | 覆盖本轮采样参数与思考深度 |
| `--timeout` / `--model-wait-timeout` / `--idempotency-key` | 设置等待超时、本机单模型排队等待秒数，或传入请求唯一标识避免超时重试时重复生成 |

## `exec`：提交智能体任务

可直接将任务提示词作为位置参数传入（传入 `-` 表示从标准输入读取），或使用 `--prompt-file FILE` 读取提示词文件（两者二选一）。

| 常用参数 | 说明 |
| --- | --- |
| `--session ID` / `--ephemeral` | 在指定已有会话中续跑，或使用不留存列表记录的临时会话（二选一） |
| `--workspace DIR` | 指定任务的工作区根目录 |
| `--preset ID` / `--preset-name NAME` / `--no-preset` | 应用指定运行预设，或显式跳过预设配置 |
| `--model NAME_OR_REF` / `--backend {auto,local,lan,online}` / `--credential ID` | 指定本次调用的模型、后端来源或已保存凭据 ID |
| `--context-size TOKENS` | 指定本次模型上下文窗口长度（`0` 使用自动值） |
| `--mode {ask,yolo}` | 遇到敏感操作时先暂停询问（`ask`），或自动批准执行（`yolo`） |
| `--isolated` | 屏蔽工作区项目指令、长期记忆、工作笔记、默认 MCP、Skills、知识库及评估角色 |
| `--read-only` / `--add-dir DIR` | 启用系统级只读沙箱；`--add-dir` 可额外挂载最多 10 个只读参考目录 |
| `--security-profile {balanced,permissive,strict,local_only}` | 指定联网与安全边界档位 |
| `--allow-terminal-network` | 允许终端命令访问网络（默认关闭） |
| `--output-format {text,json,stream-json}` | 输出纯文本、单条完整 JSON 或逐行实时 JSONL 事件流 |
| `--json-schema FILE_OR_JSON` / `-o PATH` | 按 JSON Schema 校验输出结构，并将最终结果直接写入目标文件 |
| `--detach` | 后台异步提交任务，立即返回 `run_id` |
| `--timeout` / `--run-timeout` / `--stall-timeout` / `--model-wait-timeout` | 分别设置客户端等待超时、任务总时长上限、无进展超时与本机单模型排队等待时间（秒） |
| `--temperature` / `--max-tokens` / `--top-p` / `--top-k` / `--min-p` / `--repeat-penalty` / `--seed` / `--thinking` | 按单次运行覆盖采样参数、随机种子与思考深度 |

工具白名单、文件附件与系统提示词覆盖等完整选项可通过 `modx exec --help` 查看。

## `run`：查询与控制运行中的任务

跨宿主查询或控制外部调用方创建的任务时，可配合 `--host-id NAME` 与 `--allow-session SESSION_ID`。

| 子命令 | 说明 |
| --- | --- |
| `run get <RUN_ID>` | 查看指定任务的当前状态与输出摘要 |
| `run list` | 列出任务记录，支持 `--session`、`--active` / `--inactive`、`--state`、`--limit` |
| `run stop <RUN_ID>` | 中止正在运行的任务 |
| `run steer <RUN_ID> "<内容>"` | 向运行中的任务补充指令或调整方向，可追加 `--attach PATH` 附加工作区文件 |
| `run respond <RUN_ID>` | 当任务以退出码 `6` 暂停时回应审批或提问，需传入 `--interaction ID` 与 `--action {answer,continue,approve,approve_with_network,reject,stop}`（回答选择题时传入 `--answers-json`） |
| `run watch <RUN_ID...>` | 统一监听一个或多个后台任务，`--all` 等待全部结束（默认），`--any` 任一结束即返回 |
| `run file <RUN_ID> <FILE_ID>` | 读取或导出任务产出的结果文件（支持 `--max-bytes`，默认 `262144`） |

## `session`：管理会话与上下文

| 子命令 | 说明 |
| --- | --- |
| `session create` | 创建空会话，支持 `--workspace`、`--title`、`--preset` / `--preset-name`、`--mode`、`--model` |
| `session list` | 列出本地会话，支持 `--search`、`--archived`、`--workspace`、`--host-id`、`--include-ephemeral` |
| `session context <SESSION_ID>` | 查询指定会话当前的上下文占用与剩余容量 |
| `session compact <SESSION>` | 手动压缩空闲会话的历史上下文，支持 `--keep-recent N`（`1–200`）保留最近若干条消息 |
| `session clean` | 批量清理历史会话，支持 `--ephemeral`、`--archived`、`--older-than 7d`、`--workspace`、`--dry-run`、`-y`（非交互脚本中须传入 `-y` 且至少指定一项筛选条件） |
| `session messages <SESSION>` | 查看会话中的完整消息记录 |
| `session update-config <SESSION>` | 更新空闲会话的模型与运行配置 |
| `session show` / `rename` / `archive` / `unarchive` / `delete` | 查看详情、重命名、归档、取消归档或删除会话 |

## `model`：管理本地、局域网与在线模型

| 子命令 | 说明 |
| --- | --- |
| `model list` | 列出已配置模型，支持 `--backend` 按来源过滤（如 `local`、`lan`、`online`、`decision`） |
| `model status` | 查看当前已加载至内存的本地模型运行状态与推理地址 |
| `model register <PATH>` | 以只读方式原地登记本地模型文件或目录，支持 `--name`、`--category`、`--mmproj`、`--schema` |
| `model probe <MODEL>` | 测试模型连通性并读取上下文窗口上限 |
| `model load <MODEL>` | 加载本地模型，支持 `--context-size`、`--ttl`（空闲自动卸载秒数，`60–86400`）、`--wait-timeout`、`--no-wait` |
| `model cancel` / `model unload` | 取消正在加载的模型，或卸载已加载模型以释放内存 |
| `model detail [MODEL]` / `model config [MODEL]` | 查看模型详细参数，或配置上下文、并发槽位、组件（`--addon`）、扩展参数（`--param`）与恢复默认值（`--reset`） |
| `model import-lora <BASE_MODEL> <PATH>` / `model loras` / `model delete-lora` | 为基础模型导入、查看或移除 LoRA 适配器登记 |
| `model remove` / `model delete` | 移除模型登记记录（磁盘原始模型文件保留），支持 `-y` |

## `preset` 与 `service`

- **`preset`**：支持 `list`、`show`、`select`（设为默认）、`create`（支持 `--from-preset`、`--from-session`、`--file`）、`update`、`edit`、`delete`、`export`（`-o FILE`）与 `import`。
- **`service`**：直接调用应用内业务模块接口：
  - `service list [--module <模块名>]`：列出支持的操作（涵盖数据处理、模型训练、RSI、定时任务、决策模型与消息通知）。
  - `service describe <ACTION_ID>`：查看指定操作的输入参数定义。
  - `service invoke <ACTION_ID>`：通过 `--params-json` 或 `--params-file` 执行操作；写操作建议传入 `--request-key <唯一标识>`，防止超时重试时重复触发同一操作。
  - `service receipt <REQUEST_KEY>` / `service respond <REQUEST_KEY>`：查询执行回执，或对等待审批的操作执行 `--decision {approve,reject}`。

## `setup`、`daemon`、`logs` 与扩展管理

- **`setup`**：
  - 基础初始化与环境：无参数运行进入交互配置向导；`--list` 查看当前配置摘要；`--accept-license` 确认用户许可；`--local-model <FILE>` 登记本地模型；`--install-runtime` 安装本地推理运行库；`--install-env <all|agent|tts|code>` 安装 Python 组件环境（Linux 环境另支持 `vllm`，支持 `--mirror {PYPI,ALIYUN,TENCENT}` 与 `--upgrade-env`）。
  - 数据库恢复码管理（以下三项互斥，且不可与 `--list` 或其他 `setup` 参数混用）：
    - `modx setup --generate-recovery-key`：生成或轮换 CLI 本地数据库的自持恢复码（仅显示一次；替换已有恢复码时交互模式需二次确认，非交互或 `--json` 模式须传入 `--yes`）。
    - `modx setup --verify-recovery-key`：只读核验已备份的恢复码是否与当前数据库匹配。
    - `modx setup --unlock-recovery`：当设备环境变更导致本地数据库锁定时，凭恢复码解锁并重新绑定至当前设备。
    - 核验与解锁不接受明文命令行参数，默认在终端隐藏输入；非交互或 `--json` 模式下需通过 `--recovery-key-env <变量名>` 从环境变量读取（不可与 `--generate-recovery-key` 混用）。
- **`daemon` 与 `logs`**：`daemon start` / `status` / `stop` / `list` 管理后台常驻引擎；`logs [--follow]` 查看或持续追踪运行日志。
- **`kb`、`skill`、`tool` 与 `mcp`**：
  - `modx kb`：`list` 查看已登记知识库；`import <PATH>` 导入桌面端构建的 `*_meta.json` 或索引目录；`delete [-y]` 移除登记。
  - `modx skill`：`list` 列出可用 Skills；`inspect` 查看详细定义。
  - `modx tool`：`list` 查看内置工具分组及对应运行环境就绪状态。
  - `modx mcp`：`list`、`add`、`update`、`remove`、`enable`、`disable`、`test`、`reconnect`、`auth`；敏感凭据与请求头支持通过 `--env-file`、`--header-file`、`--bearer-token-file`（或对应的 `*-stdin` 参数）传入，避免明文写入终端历史。

## 相关文档

- [ModxAI CLI 概览与安装](./overview.md)
- [交互终端（TUI）](./tui.md)
- [外部智能体调用](./external-agents.md)
- [并行与角色委派](./delegation.md)
- [局域网推理](./lan.md)
- [让智能体操作应用功能](../agent/app-services.md)
