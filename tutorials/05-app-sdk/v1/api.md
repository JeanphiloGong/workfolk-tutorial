# A1 App SDK、Host 与控制室 · 接口

`new AppHost(kernel)` 创建本地注册表。`install(pkg)` 注册一次并返回初始 Frame。`submit(id, name, input, expectedRevision)` 执行已注册命令并返回新帧。`list()`、`current(id)`、`replay(id)` 返回副本。`Frame` 包含 `version`、`revision`、`command`、`projection` 和本次 `events`。

`createSharedWorldPackage(runtime?)` 接受 K1 的 Pi Runtime；`sharedWorldPackage` 是使用 Fake Runtime 的默认包。`brief` 的投影包含 `research`、`researchError`、`writing`、`writer`、`blockedReason`、`desk` 和 `briefing`。`researchError` 说明研究失败原因，`blockedReason` 说明写作还缺什么；两者无异常时为 `null`。

`GET /api/apps` 枚举 Manifest。`GET /api/apps/{id}/current` 和 `/replay` 读取当前帧和历史帧。`POST /api/apps/{id}/commands` 要求 `Content-Type: application/json` 和 `{name,input,expectedRevision}`。HTTP 400 表示输入无效，403 表示来源或权限拒绝，404 表示 App 或命令不存在，409 表示状态冲突。控制室遇到 409 只重读 `/replay`，保留输入和拒绝提示。重读失败时停用提交，允许手动刷新。

[设计与数据流](../v0/design.md) · [实施正文](05-app-sdk.md)
