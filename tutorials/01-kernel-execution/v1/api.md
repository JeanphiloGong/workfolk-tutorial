# K0 Kernel 执行核心 · 接口

`Kernel.run(task, agent, runtime)` 返回 `Promise<Run>`。`Task` 使用 `id`、`appId`、`workflowId` 和 JSON `input`。`AgentProfile` 绑定 Agent ID 与 Runtime ID。`Runtime.execute(input, context)` 接收该 Run 的 `Session` 并返回 JSON。Runtime 抛错映射为 `Run.status='failed'` 和 `error`。任务重复或 Runtime ID 不匹配直接拒绝调用。

`history(appId?)` 返回事件快照。每条事件有 `appId`、`runId`、从 1 开始的全局 `sequence`、`type` 和对应字段。事件序列从 `run.started` 到一个终态。

[设计与数据流](../v0/design.md) · [实施正文](01-kernel-execution.md)
