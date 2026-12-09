# K1 Runtime 与副作用边界 · 接口

`ToolAccess.declared` 列出 App 的 Capability，`tools` 提供受信任工具的实现，`approvals` 由上层可信策略提供。`Approval` 绑定 App ID、Task ID、能力、批准者和到期时间。`callTool(name, input)` 返回 `Promise<Artifact>`，拒绝与执行失败均抛错并形成相应事件。`Tool.repeatable` 描述恢复时能否重做，K2 会读取它。`piSourceRuntime(model, streamFn)` 注册 `read_source({ source: string })` 并用成功 Artifact 值作为 Run 输出。

[设计与数据流](../v0/design.md) · [实施正文](02-kernel-runtime.md)
