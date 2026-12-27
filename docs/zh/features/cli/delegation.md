# 并行与角色委派

> v1.2.2
> 2026-12

在命令行环境中使用 ModxAI 处理多模块或长耗时任务时，支持两种互补的并行协作方式：一种是由外部智能体或自动化脚本担任总控，在后台并发调度多个 `modx` 任务；另一种是直接提交整体目标，由 ModxAI 主角色在内部并行委派多个子角色。

## 方式一：由外部智能体或脚本并发调度任务

当上层编程助手或编排脚本已完成任务拆分时，可通过 `modx exec --detach` 一次性在后台提交多个相互独立的子任务，再使用 `modx run watch` 统一监听完成状态：

1. **并发提交后台任务**：传入 `--detach` 会立即返回任务 `run_id` 而不阻塞当前终端；建议指定统一的 `--host-id` 便于分组管理，并为只读核查任务开启 `--ephemeral`、`--isolated` 与 `--read-only`：

   ```sh
   # 任务 1：只读核查模块 A
   modx exec --detach --ephemeral --isolated --read-only --host-id review-batch \
     --mode yolo --model "<模型名称>" --workspace ./module-a --add-dir . \
     --prompt-file ./brief-a.md --model-wait-timeout 180 --json

   # 任务 2：只读核查模块 B
   modx exec --detach --ephemeral --isolated --read-only --host-id review-batch \
     --mode yolo --model "<模型名称>" --workspace ./module-b --add-dir . \
     --prompt-file ./brief-b.md --model-wait-timeout 180 --json
   ```

2. **统一等待结果**：默认 `--all` 会等待全部任务结束（或暂停等待确认）后返回；若希望按完成先后顺序流式消费结果，可将 `--all` 替换为 `--any`：

   ```sh
   modx run watch <run_id_1> <run_id_2> --all --host-id review-batch \
     --stall-timeout 300 --output-format stream-json > ./progress.jsonl
   ```

3. **运行中补充指令或单独中止**：若某项任务需要调整检索范围，可执行 `modx run steer <run_id> "<补充指令>"` 实时修正，或执行 `modx run stop <run_id>` 单独终止该任务，同批次其他任务不受影响。

## 方式二：由 ModxAI 主角色在内部并行委派子角色

若不希望在外部脚本中手动拆分任务，可在 ModxAI 中配置多个职责不同的委派子角色，由主角色自行分工调度：

1. 运行 `modx` 打开交互终端，输入 `/agent` 进入运行配置面板（也可在桌面端 ModxAI Studio 的「运行配置」中完成设置并保存为预设）。
2. 添加一个或多个委派子角色，分别设置模型、系统提示词、工具权限，以及是否启用「只读模式」与「隔离模式」。
3. 在主角色设置中确认允许调用的子角色范围与「并发上限」（默认 `4`，可设 `1–16`）。
4. 正常提交任务即可。主角色在后台等待子角色返回结果期间会自动挂起，不额外消耗模型轮次与 Token；使用 `modx exec --output-format stream-json` 执行时，事件流中也会实时输出各子任务的启动、完成或取消状态。

桌面端配置界面与「后台任务」面板说明详见[任务委派与后台任务](../agent/delegation.md)。

## 使用注意事项

- **单层委派深度与加速继承**：内部主角色可同时并行委派多个子角色（新建子角色默认开启「思考」开关），子角色不支持继续向下委派下一级角色。若当前配置启用了「决策加速」，子角色会自动继承「网页筛选」「文件筛选」与「安全审查」规则，「回复评估」仅作用于主角色。
- **本机单模型排队控制**：多个并行任务共用本机同一个本地聊天模型时，推理请求将按顺序排队处理。外部脚本并发提交时建议传入 `--model-wait-timeout 180`（单位：秒）预留排队等待时间，或结合[局域网推理](./lan.md)与在线模型分担并发负载。

## 相关文档

- [外部智能体调用](./external-agents.md)
- [命令参考](./commands.md)
- [交互终端（TUI）](./tui.md)
- [局域网推理](./lan.md)
- [任务委派与后台任务（桌面端）](../agent/delegation.md)
- [角色配置](../agent/roles.md)
