# A1 App SDK、Host 与控制室 · 接口

`new AppHost(kernel)` 创建本地注册表。`install(pkg)` 注册一次并返回初始 Frame。`submit(id, name, input, expectedRevision)` 执行已注册命令并返回新帧。`list()`、`current(id)`、`replay(id)` 返回副本。`Frame` 包含 `version`、`revision`、`command`、`projection` 和本次 `events`。\n\n`GET /api/apps` 枚举 Manifest。`GET /api/apps/{id}/current` 和 `/replay` 读取当前帧和历史帧。`POST /api/apps/{id}/commands` 要求 `Content-Type: application/json` 和 `{name,input,expectedRevision}`。HTTP 400 表示输入无效，403 表示来源或权限拒绝，404 表示 App 或命令不存在，409 表示状态冲突。

[设计与数据流](../v0/design.md) · [实施正文](05-app-sdk.md)
