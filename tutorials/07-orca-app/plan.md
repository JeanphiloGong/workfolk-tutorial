# A3 Orca-style Goal 与 Worktree

- id: apps/orca
- kind: leaf
- mode: backend

完成 Goal、Coordinator、WorkerTask、Worktree diff、审查和清理。从两条工具调用记录看到各自的批准和产物。

| 本地版本 | 类型 | 入口 |
| --- | --- | --- |
| apps/orca/V0 | 设计 | [计划](v0/plan.md) · [正文](v0/design.md) |
| apps/orca/V1 | 实施 | [计划](v1/plan.md) · [正文](v1/07-orca-app.md) · [接口](v1/api.md) |

## 基线与交接

运行仓库 `385e45f` 加上 A2 的已重放改动。沿用 A1 的 `AppHost` 与 `ScopedRun`、A2 的表单客户端和 K1 的审批。`orcaPackage(tempParent)` 将 Git 和文件系统调用限制在这次工具自行创建的临时目录。

前置章节 [A2](../06-multica-app/v1/06-multica-app.md)。

A4 用 Kernel Artifact 的输入关系串起研究与草稿。 [A4 计划](../08-social-content-app/plan.md)
