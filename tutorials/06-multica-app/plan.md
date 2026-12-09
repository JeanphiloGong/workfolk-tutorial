# A2 Multica-style Issue 交付

- id: apps/multica
- kind: leaf
- mode: backend

创建 Issue、分配执行者、生成可评审成果，并通过 Review Gate 完成交付。浏览器可执行完整流程。

| 本地版本 | 类型 | 入口 |
| --- | --- | --- |
| apps/multica/V0 | 设计 | [计划](v0/plan.md) · [正文](v0/design.md) |
| apps/multica/V1 | 实施 | [计划](v1/plan.md) · [正文](v1/06-multica-app.md) · [接口](v1/api.md) |

## 基线与交接

运行仓库 `385e45f` 加上 A1 的已重放改动。从 A1 的 `AppPackage`、`ScopedRun`、`AppHost.submit` 和 `localServer` 接入，Kernel 保持通用。项目与 Issue 保存在 App 实例中。

前置章节 [A1](../05-app-sdk/v1/05-app-sdk.md)。

A3 使用同一个 App SDK，将执行门槛换成 Worktree 的创建、审查与清理。 [A3 计划](../07-orca-app/plan.md)
