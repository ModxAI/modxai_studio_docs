# 外部智能体调用

> v1.2.2
> 2026-12

如果你日常使用终端编程助手、支持 MCP 的外部智能体或自建自动化脚本，可通过 ModxAI CLI 直接调度本机与局域网模型、智能体执行内核，以及数据处理、模型微调、自我改进（RSI）、定时任务与决策模型等应用内功能。

外部调用无需启动桌面图形界面，也不受限于固定的界面预设，可按单次任务精确指定模型、工作区权限、只读沙箱与 JSON 输出契约。

## 典型集成场景

- 由上层编程助手将批量代码初筛、长文档分类或敏感本地资料分析分派给本机或局域网模型并行处理，仅回收精简的结构化结果。
- 在 CI 流水线或批处理脚本中，要求模型严格按指定 JSON Schema 输出检查结论并直接写入结果文件。
- 由外部智能体通过服务接口自动串联数据清洗、模型微调、RSI 调优、决策评测与定时任务。
- 通过标准 MCP 或 JSON-RPC 长连接将 ModxAI 挂载为外部客户端的常驻本地能力底座。

## 单次命令调用（`modx exec` 与 `modx chat`）

脚本与自动化流程支持两类单次命令入口：需要自主调用工具、读写工作区或按 JSON Schema 校验输出时使用 `modx exec`；仅需轻量模型问答或结合知识库直接生成回复时使用 `modx chat`（同样支持 `--session`、`--kb`、`--output-format {text,json,stream-json}` 与 `-o`）。

`modx exec` 常用自动化输出选项：

- `--output-format json`：执行完成后输出单条完整 JSON 结果。
- `--output-format stream-json`：按行实时输出状态、工具调用与最终结论（JSONL 事件流）。
- `--json-schema <文件路径或 JSON>`：校验模型最终回复是否符合指定 JSON Schema 结构。
- `-o <文件路径>`：将最终回复或通过校验的 JSON 直接写入目标文件，不混入中间运行日志。

当多个并发脚本共用本机同一张显卡或统一内存上的本地模型时，建议配合 `--model-wait-timeout <秒>` 让后续任务有序排队等待模型槽位空闲，并设置 `--stall-timeout <秒>` 对长时间无有效进展的任务及时止损。

## 执行隔离与只读边界

外部智能体派发子任务时，通常需要干净可复现的上下文并防止误改主仓库文件，可按需组合以下参数：

| 参数 | 作用 |
| --- | --- |
| `--ephemeral` | 使用临时会话执行，完成后不写入日常会话列表（不可与 `--session` 同时传入） |
| `--isolated` | 屏蔽工作区全局指令、个人长期记忆、工作笔记、默认 MCP、Skills、知识库及评估角色 |
| `--read-only` | 启用系统级只读沙箱并移除所有写入类工具（若系统沙箱不可用将自动禁用终端命令工具） |
| `--add-dir <目录>` | 额外开放只读参考目录（可重复传入，最多 10 个），便于子任务查阅主仓库代码而禁止修改 |
| `--security-profile <档位>` | 指定联网与安全策略：`balanced`（默认）、`permissive`、`strict` 或 `local_only`（纯本机离线） |
| `--allow-terminal-network` | 终端命令默认断网；仅在任务明确需要终端访问网络时开启 |

## 后台并发编排与运行期控制

### 并发提交与统一监听

需要同时核查多个模块时，可追加 `--detach` 异步提交任务以立即获取 `run_id`，随后通过 `modx run watch` 统一监听完成状态：

- `modx exec --detach ... --json`：提交后台任务并立即返回 `run_id`。
- `modx run watch <run_id_1> <run_id_2> --all`：等待全部任务结束（或暂停等待确认）后返回（默认行为）。
- `modx run watch <run_id_1> <run_id_2> --any`：任意一项任务率先完成即立即返回，适合流水线增量处理。

若 `run watch` 达到 `--timeout` 等待时限退出，仅结束当前监听进程，不会终止后台仍在运行的任务。

### 运行中补充指令（`modx run steer`）

无头命令模式下，向正在运行的同一会话重复提交 `exec` 会被拒绝。如需向运行中的任务补充条件或调整执行方向，可使用 `run steer`：

```sh
modx run steer <run_id> "跳过集成测试目录，重点核查核心业务模块"
```

如需同时附加工作区内的参考文件，可追加 `--attach <相对路径>`。

### 回应审批与提问（退出码 `6`）

在 `--mode ask` 模式下，若任务中途需要人工批准工具操作或回答提问，`modx exec` 或 `modx run watch` 会以退出码 `6` 返回。从输出 JSON 中提取 `run_id` 与 `interaction_id` 后，可通过 `modx run respond` 处理：

```sh
# 批准工具操作（若该终端命令需临时联网，可将 approve 换为 approve_with_network 仅本次放行联网）
modx run respond <run_id> --interaction <interaction_id> --action approve

# 回答选择题（传入选项 ID）
modx run respond <run_id> --interaction <interaction_id> \
  --action answer --answers-json '[{"question_id":"q1","option_id":"o1"}]'

# 拒绝工具操作或跳过提问
modx run respond <run_id> --interaction <interaction_id> --action reject
```

回应完成后再次执行 `modx run watch <run_id>` 即可继续等待任务结束。

## 直接调用应用内业务模块（`modx service`）

无需启动聊天会话，命令行可直接列出并调用数据处理、模型训练、RSI、定时任务与决策模型等模块的服务操作：

```sh
# 1. 查看支持的操作列表（可通过 --module 按模块过滤，如 dataset、training、rsi、schedule、decision）
modx service list --json

# 2. 查看指定操作的参数结构说明
modx service describe schedule.list --json

# 3. 执行操作
modx service invoke schedule.list --params-json '{}' --json
```

对于创建任务、启动训练等写操作，建议传入唯一的 `--request-key <自定义标识>`，避免脚本超时重试时重复触发；遇到需要确认的操作时，可通过 `modx service respond <request_key> --decision approve`（或 `reject`）完成审批。

## 长连接接入：MCP 与 JSON-RPC

- **`modx mcp-serve`**：通过标准 MCP stdio 协议将 ModxAI 接入支持 MCP 的外部客户端（如 Claude Code 等），同时暴露智能体任务工具、应用服务工具与直连对话工具（`chat_send`、`chat_get`、`chat_stop`、`chat_session_*`）。
- **`modx rpc`**：通过 stdio 提供 JSON-RPC 2.0 长连接服务，覆盖 `run.*`、`session.*`、`chat.*`、`model.*` 与 `service.*` 方法，适合自建编排器持续收发流式事件（需跨工作区操作时可追加 `--allow-any-workspace`）。

### MCP 客户端接入配置示例

在项目的 `.mcp.json` 或客户端的 `mcpServers` 配置文件中添加：

```json
{
  "mcpServers": {
    "modxai": {
      "command": "modx",
      "args": [
        "mcp-serve",
        "--host-id",
        "external-agent",
        "--allow-workspace",
        "/path/to/your/workspace",
        "--security-profile",
        "balanced"
      ]
    }
  }
}
```

若外部客户端启动子进程时未加载系统 `PATH`，可将 `"command"` 替换为 `modx` 可执行文件的实际绝对路径（各平台默认路径见 [ModxAI CLI 概览与安装](./overview.md#默认目录说明)）。

常用启动参数说明：

| 参数 | 说明 |
| --- | --- |
| `--host-id <名称>` | 为当前外部客户端指定固定宿主标识，便于跨进程重启查询其创建的会话与任务 |
| `--allow-workspace <目录>` | 授权访问的工作区根目录，可重复传入多个（默认仅允许当前启动目录） |
| `--allow-session <SESSION_ID>` | 额外授权访问指定的已有本机会话 |
| `--security-profile <档位>` | 联网与安全边界档位（`balanced`、`permissive`、`strict`、`local_only`） |
| `--allow-terminal-network` | 允许终端命令访问网络（默认关闭） |
| `--allow-session-mutation` | 允许修改已有会话的保存配置（默认关闭） |
| `--allow-model-admin` | 允许加载、卸载或变更本地模型登记（默认关闭） |

### 默认最小权限边界

为保障本地文件与配置安全，`modx` 在外部接入通道上默认启用四项安全约束：

1. **高权限开关默认关闭**：终端联网、修改已有会话配置、加载或卸载模型在 `mcp-serve` 与 `rpc` 模式下默认关闭，需在启动参数中显式放行。
2. **禁止外部模型自动代批**：触发高风险工具确认时，外部模型无法通过 MCP 通道自动代为批准，必须由用户在宿主客户端或本机终端显式确认。
3. **禁止篡改全局 MCP 配置**：外部智能体仅能选用本地已登记的 MCP 工具，无法自行增删或重连全局 MCP 服务。
4. **仅允许调用已登记模型**：单次运行参数不支持临时传入未登记的第三方 API 地址或密钥，防止本地数据被导向未知外部端点。

## 脚本编排示例

### 示例一：只读隔离审查代码并输出经 Schema 校验的 JSON

```sh
modx exec \
  --ephemeral \
  --isolated \
  --read-only \
  --mode yolo \
  --model "your-model-name" \
  --workspace ./review-slice \
  --add-dir ./main-repo \
  --prompt-file ./review-brief.md \
  --json-schema ./review-verdict.schema.json \
  --model-wait-timeout 180 \
  --stall-timeout 300 \
  --output-format stream-json \
  -o ./verdict.json > ./run.jsonl
```

### 示例二：并发处理多个目录并在完成后清理临时会话

```sh
# 1. 后台并发提交两个隔离任务并提取 run_id
RUN_A=$(modx exec --detach --ephemeral --isolated --host-id batch-1 \
  --mode yolo --model "your-model-name" --workspace ./slice-a \
  --prompt-file ./task-a.md --model-wait-timeout 180 --json | python3 -c "import sys,json; print(json.load(sys.stdin)['run_id'])")

RUN_B=$(modx exec --detach --ephemeral --isolated --host-id batch-1 \
  --mode yolo --model "your-model-name" --workspace ./slice-b \
  --prompt-file ./task-b.md --model-wait-timeout 180 --json | python3 -c "import sys,json; print(json.load(sys.stdin)['run_id'])")

# 2. 统一等待两个任务完成
modx run watch "$RUN_A" "$RUN_B" --all --host-id batch-1 \
  --stall-timeout 300 --output-format stream-json > ./watch.jsonl

# 3. 批量清理本批次的临时会话记录
modx session clean --ephemeral --host-id batch-1 -y --json
```

## 相关文档

- [ModxAI CLI 概览与安装](./overview.md)
- [命令参考](./commands.md)
- [并行与角色委派](./delegation.md)
- [局域网推理](./lan.md)
- [让智能体操作应用功能](../agent/app-services.md)
- [MCP 概览](../mcp/overview.md)
