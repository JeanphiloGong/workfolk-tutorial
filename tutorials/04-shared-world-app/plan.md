# A0 Shared World 协作

- id: apps/shared-world
- kind: leaf
- mode: backend

在 Shared World 中运行一次研究。写作者同时看到简报依赖和资源让渡，失败时可以看到研究中止。

| 本地版本 | 类型 | 入口 |
| --- | --- | --- |
| apps/shared-world/V0 | 设计 | [计划](v0/plan.md) · [正文](v0/design.md) |
| apps/shared-world/V1 | 实施 | [计划](v1/plan.md) · [正文](v1/04-shared-world-app.md) · [接口](v1/api.md) |

## 基线与交接

运行仓库 `385e45f` 加上 K2 的已重放改动。复用 `World.dispatch`、`consumerActivity`、`exclusiveResource` 和 `DeterministicSourceTool`。`SharedWorldApp` 是唯一协调 World 和 Kernel 的调用方。

前置章节 [K2](../03-kernel-recovery/v1/03-kernel-recovery.md)。

A1 把 Shared World 注册为 App Package，将私有 World 快照映射成 Host 控制室可读取的投影。 [A1 计划](../05-app-sdk/plan.md)
