# Kernel 边界契约

Kernel 保存多个 App 共用的执行事实。K0 建立执行身份，K1 加入工具和审批，K2 约束持久化、重放和恢复。 [Kernel 教程入口](../tutorials/01-kernel-execution/plan.md)

| 对象 | 教程契约 |
| --- | --- |
| `Task` | `id`、`appId`、`workflowId`、`input`，K1 可附上 `inputArtifactIds` |
| `AgentProfile` | Agent ID 与固定 Runtime ID |
| `Run` | 一次尝试，保存 Task、Session、`attempt`、状态、输出和错误。K2 加入 `leaseUntil` |
| `Session` | 关联本次 Run、Agent ID 和 Runtime ID |
| `Runtime` | `execute(input, context)` 返回 JSON 值或抛出错误 |
| `KernelEvent` | 全局递增的 `sequence`、`appId`、`runId`、事件类型和对应字段 |
| `ToolCall` | 调用的 ID、工具名、Capability、输入和是否可重做 |
| `Approval` | 绑定 App、Task、Capability、批准者和到期时间 |
| `Artifact` | 工具调用 ID、来源 Run、产物值和输入 Artifact ID 列表 |
| `Checkpoint` | 已提交的事件数和完整事件列表的 SHA-256 |

## Task 与工具

`Kernel.run(task, agent, runtime, access?)` 的 Task ID 在 App 内唯一，重复提交和 Runtime 不匹配在创建 Run 前停止。运行开始后依次记录 `run.started`、工具事实、Run 终态。K1 的 Runtime 通过 `context.callTool(name, input)` 申请执行。

Kernel 从可信调用方取得工具、Capability 和批准。调用前检查该工具已注册，能力已声明，Task 绑定的批准仍有效。通过后写入 `tool.requested`，执行成功写入含 Artifact 的 `tool.succeeded`，工具抛错写入 `tool.failed`。缺少权限时写入 `tool.rejected`，工具保持未调用。 [K1 接口](../tutorials/02-kernel-runtime/v1/api.md)

## 提交、回放与恢复

K2 的可选 `FileJournal` 使用 `{version, events, checkpoint}`，由单写入进程以原子替换提交文件。事件先提交再推进内存。独立进程校验文件并从有序事实重建 Run，回放路径只需要日志。默认 Kernel 使用内存。E0 的 `WORKFOLK_JOURNAL` 只保存执行事实，不能恢复 Host 帧或 App 状态。`workflowId` 用于关联任务，不负责调度步骤。

`cancel(runId)` 关闭该 Run 的结果提交边界。Lease 过期后的完成和工具结果被丢弃。显式重试活动过期的 Run 时先记录 `run.interrupted`，再创建新的尝试。已有后续尝试、已成功、仍有有效 Lease 或曾请求不可重做的工具，都会拒绝同一 Run 的重试。外部工具动作与日志文件各自提交，无法确认已发生的动作由操作者检查。 [K2 接口](../tutorials/03-kernel-recovery/v1/api.md)

`tool.requested` 表示已经获准请求工具，缺少 `tool.succeeded` 不足以证明工具没有改变外部状态。Kernel 不替 App 推断效果。A0 只发布成功 Run 与工具确认值一致的简报；E0 通过目标升级记录核对生效事实，不能根据 Run 失败直接重做升级。

## App 所有权

App 验证领域命令并决定状态何时推进。Goal、Activity、Resource、Issue、角色、Brief 等业务对象由各 App 保存。Kernel Event 可以作为证据进入 App 投影，App 的业务 revision 由 Host 管理。 [App Package 契约](app-package.md)
