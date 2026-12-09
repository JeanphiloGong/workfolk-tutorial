# E0 多 App 集成、Registry 与 App Builder

- id: platform/extensibility
- kind: leaf
- mode: backend

在同一个 Host 安装七个 App，完整运行既有流程，并跑通一个经过测试与审批的速记升级、回滚、卸载与重新安装。

| 本地版本 | 类型 | 入口 |
| --- | --- | --- |
| platform/extensibility/V0 | 设计 | [计划](v0/plan.md) · [正文](v0/design.md) |
| platform/extensibility/V1 | 实施 | [计划](v1/plan.md) · [正文](v1/08-extensibility.md) · [接口](v1/api.md) |

## 基线与交接

运行仓库 `385e45f` 加上 NW 的已重放改动。沿用 `AppHost` 的安装作用域、命令 revision 和帧历史。沿用 K2 `FileJournal` 验收重启读取。Registry 和 App Builder 都在 Kernel 外实现。

前置章节 [NW](../09-new-world-app/v1/09-new-world-app.md)。

最终验收依赖 P0 已声明的对象边界和所有教程的 reader check。依次从路线图和 K0 基线进入即可复现。 [教程路线图](../README.md)
