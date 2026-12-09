# NW New World 能源季度

- id: apps/new-world
- kind: leaf
- mode: backend

在浏览器征求财政建议、提交合法政策，看到第 2 季度的预算和供需。角色无权或超预算时保留旧季度。

| 本地版本 | 类型 | 入口 |
| --- | --- | --- |
| apps/new-world/V0 | 设计 | [计划](v0/plan.md) · [正文](v0/design.md) |
| apps/new-world/V1 | 实施 | [计划](v1/plan.md) · [正文](v1/09-new-world-app.md) · [接口](v1/api.md) |

## 基线与交接

运行仓库 `385e45f` 加上 A4 的已重放改动。复用 `AppPackage`、`ScopedRun` 和控制室表单客户端。场景、Role、Actor、预算与结算属于 `new-world.ts`，运行身份和事实由 Kernel 记录。

前置章节 [A4](../08-social-content-app/v1/08-social-content-app.md)。

E0 把这个 App 与四个验证 App 一起安装，再用一项新 App 的升级证明生命周期独立。 [E0 计划](../08-extensibility/plan.md)
